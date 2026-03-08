# Paprika vs Geth (go-ethereum): A Detailed Side-by-Side Comparison

## 1. What Is Paprika?

Paprika is a **high-performance, custom implementation of Ethereum's State and Storage trees** built in C# (.NET) by the Nethermind team. It is **not** a full Ethereum client — it is a specialized **storage engine** designed to replace the underlying state storage mechanism in Ethereum execution clients. It focuses exclusively on:

- Storing and retrieving account state and contract storage
- Computing Merkle/Patricia trie root hashes
- Managing block-level state transitions (latest, safe, finalized)
- Providing ACID-compliant persistent storage via memory-mapped files

Paprika is designed to plug into Nethermind (an Ethereum execution client) as a faster alternative to traditional trie + LevelDB storage.

## 2. What Is Geth?

Geth (go-ethereum) is the **most widely used full Ethereum client**, written in Go. It is a **complete implementation** covering:

- P2P networking (devp2p)
- Transaction pool (txpool)
- EVM execution
- Consensus engine integration (Beacon chain via Engine API)
- State storage (StateDB + Merkle Patricia Trie + LevelDB/Pebble)
- JSON-RPC API server
- Account management, mining (legacy), and more

## 3. Scope Comparison

| Aspect | Paprika (C#) | Geth (Go) |
|--------|-------------|-----------|
| **Scope** | State storage engine only | Full Ethereum client |
| **Language** | C# (.NET) | Go |
| **Project** | Part of Nethermind ecosystem | Standalone reference client |
| **Networking** | None | Full devp2p stack |
| **EVM** | None | Full EVM implementation |
| **Transaction Pool** | None | Full txpool |
| **Consensus** | None (receives finalized data) | Engine API + legacy |
| **RPC** | None | Full JSON-RPC server |
| **State Storage** | Core focus | One component among many |

---

## 4. Architecture: Side-by-Side

### 4.1 Overall Structure

**Geth's Architecture:**
```
┌─────────────────────────────────────────────────┐
│                    JSON-RPC API                  │
├──────────┬──────────┬──────────┬────────────────┤
│  TxPool  │  Miner   │  Engine  │   Downloader   │
│          │ (legacy) │   API    │                 │
├──────────┴──────────┴──────────┴────────────────┤
│              Block Processor / StateProcessor    │
├─────────────────────────────────────────────────┤
│                   EVM Interpreter                │
├─────────────────────────────────────────────────┤
│            StateDB (in-memory cache)             │
├─────────────────────────────────────────────────┤
│         Merkle Patricia Trie (trie package)      │
├─────────────────────────────────────────────────┤
│           LevelDB / Pebble (ethdb)               │
├─────────────────────────────────────────────────┤
│              devp2p Networking Layer              │
└─────────────────────────────────────────────────┘
```

**Paprika's Architecture:**
```
┌─────────────────────────────────────────────────┐
│         Execution Engine API (consumer)          │
│   (NewPayload, ForkchoiceUpdated from outside)   │
├─────────────────────────────────────────────────┤
│            Blockchain Component                  │
│   (latest/safe/finalized block management)       │
├──────────────────┬──────────────────────────────┤
│  Merkle Compute  │    IWorldState Interface      │
│  (pre-commit     │    (account + storage         │
│   behavior)      │     read/write)               │
├──────────────────┴──────────────────────────────┤
│               PagedDb (persistent store)         │
│          (memory-mapped files, CoW, ACID)        │
├─────────────────────────────────────────────────┤
│       Custom Page System (4KB fixed pages)       │
│   DataPage | PrefixPage | RootPage | Abandoned   │
├─────────────────────────────────────────────────┤
│   SlottedArray (SIMD-optimized in-page map)      │
│   NibblePath (zero-alloc trie path traversal)    │
└─────────────────────────────────────────────────┘
```

---

## 5. State Storage: The Core Comparison

This is where the two diverge most significantly, as this is Paprika's entire focus.

### 5.1 Data Model

**Geth — StateDB + Trie + LevelDB:**

```go
// core/state/statedb.go
type StateDB struct {
    db         Database           // trie database
    trie       Trie               // main state trie
    stateObjects map[common.Address]*stateObject  // in-memory cache
    // ...journal for rollback, snapshots, etc.
}

// core/state/state_object.go
type stateObject struct {
    address  common.Address
    data     types.StateAccount    // nonce, balance, root, codehash
    trie     Trie                  // per-account storage trie
    dirtyStorage  Storage          // modified slots
    originStorage Storage          // original slots (for rollback)
}

// core/types/state_account.go
type StateAccount struct {
    Nonce    uint64
    Balance  *uint256.Int
    Root     common.Hash    // storage trie root
    CodeHash []byte
}
```

Geth stores state in a **three-layer stack**:
1. **StateDB** — in-memory cache of `stateObject`s with journaling for EVM rollback
2. **Merkle Patricia Trie** — tree structure where nodes are RLP-encoded and keyed by hash
3. **LevelDB/Pebble** — flat key-value store on disk (`trie node hash → RLP-encoded node`)

**Paprika — Blockchain + PagedDb:**

```csharp
// Account.cs
public readonly struct Account : IEquatable<Account>
{
    public readonly UInt256 Balance;
    public readonly UInt256 Nonce;
    public readonly Keccak CodeHash;
    public readonly Keccak StorageRootHash;
}

// Data/Key.cs — Composite key used for ALL data
// Key = NibblePath (account address) + DataType + StoragePath (optional)
// DataType: Account | StorageCell | Merkle

// Chain/Blockchain.cs
public class Blockchain : IAsyncDisposable
{
    private readonly Dictionary<uint, List<CommittedBlockState>> _blocksByNumber;
    private readonly Dictionary<Keccak, CommittedBlockState> _blocksByHash;
    // Blocks are in-memory until finalized, then flushed to PagedDb
}
```

Paprika stores state in a **two-layer system**:
1. **Blockchain** — in-memory blocks (latest/safe) with parent-child relationships
2. **PagedDb** — memory-mapped file with fixed 4KB pages, Copy-on-Write, custom page allocator

There is **no intermediate key-value store** like LevelDB. Pages are accessed directly via memory-mapped pointers.

### 5.2 Trie Structure

**Geth — Standard Merkle Patricia Trie:**

```go
// trie/trie.go
type Trie struct {
    root  node             // root node (in memory)
    owner common.Hash      // trie identifier
    db    *Database        // backend database
}

// trie/node.go — Node types
type (
    fullNode struct {      // Branch node: 17 children (16 + value)
        Children [17]node
    }
    shortNode struct {     // Extension/Leaf node
        Key []byte         // compact-encoded nibble path
        Val node           // child node or value
    }
    hashNode  []byte       // Reference to node by hash (lazy load)
    valueNode []byte       // Leaf value
)
```

Geth uses the **standard Ethereum MPT** with:
- Nodes stored as **RLP-encoded blobs** in LevelDB
- Nodes addressed by their **Keccak256 hash**
- Lazy loading via `hashNode` references
- In-memory node cache for recently accessed nodes

**Paprika — Custom Flat Trie with Fanout Pages:**

```csharp
// Store/DataPage.cs — Each page IS a trie node with data + fanout
public readonly unsafe struct DataPage(Page page) : IPage<DataPage>
{
    // Data stored inline via SlottedArray (50-100 entries per page)
    // Fanout buckets point to child pages by nibble
    // Copy-on-Write: if page is from old batch, copy first

    public Page Set(in NibblePath key, in ReadOnlySpan<byte> data, IBatchContext batch)
    {
        if (Header.BatchId != batch.BatchId)
        {
            // COW: page is readonly, make a writable copy
            var writable = batch.GetWritableCopy(page);
            return new DataPage(writable).Set(key, data, batch);
        }
        // ... store in SlottedArray, overflow to child pages
    }
}

// Merkle/Node.cs — Merkle nodes stored as data entries (not separate structures)
public readonly ref struct Node
{
    public enum Type : byte
    {
        Leaf = 2,
        Extension = 1,
        Branch = 0
    }
    // Merkle nodes are stored as regular key-value entries
    // Key: (accountPath, DataType.Merkle, merklePath)
}
```

Paprika **does not use a traditional trie**. Instead:
- Data pages combine **storage + fanout** in a single 4KB page
- Each page can hold ~50-100 entries inline before fanning out
- Merkle nodes are stored as regular data entries alongside account/storage data
- No separate tree structure — the page hierarchy IS the trie
- Pages are addressed by **physical position** (DbAddress), not by hash

### 5.3 In-Page Storage

**Geth — RLP-encoded nodes in LevelDB:**

```go
// Each trie node is RLP-encoded and stored as a blob
// Key: keccak256(rlp_encoded_node)
// Value: rlp_encoded_node

// rawdb/accessors_trie.go
func ReadTrieNode(db ethdb.KeyValueReader, owner common.Hash,
                  path []byte, hash common.Hash) []byte {
    // Read from LevelDB by scheme (hash-based or path-based)
}
```

Every trie node is serialized to RLP, hashed, and stored as `hash → rlp_bytes` in a flat KV store. This means:
- Every node access = hash lookup + RLP decode
- No data locality — sibling nodes can be anywhere on disk
- LevelDB handles compaction, caching, and disk layout

**Paprika — SIMD-optimized SlottedArray in fixed pages:**

```csharp
// Data/SlottedArray.cs
public readonly ref struct SlottedArray
{
    // Layout within a 4KB page:
    //   [Header (8 bytes)]
    //   [Vector of key hashes (32 bytes, SIMD-aligned)]
    //   [Vector of Slot entries (32 bytes)]
    //   [Vector of key hashes...]
    //   [Vector of Slot entries...]
    //   ...gap...
    //   [variable-length data growing from end ←]

    // Search uses SIMD vectorized comparison:
    // - Vector256 on x64 (AVX2): compare 16 hashes at once
    // - Vector128 on ARM (NEON): compare 8 hashes at once

    public bool TryGet(in NibblePath key, byte preamble, out ReadOnlySpan<byte> data)
    {
        // 1. Compute hash of the key
        // 2. SIMD scan: compare hash against all slots in parallel
        // 3. On match: verify full key, return data span
    }
}
```

Key differences:
- Data is stored **inline within fixed-size pages** — no separate KV store
- SIMD vectorized search within pages — much faster than hash table lookups
- Related data (account + its storage) can share the same page — excellent locality
- No RLP for storage; only used for Merkle hash computation

### 5.4 Persistence

**Geth — LevelDB/Pebble:**

```go
// ethdb/leveldb/leveldb.go
type Database struct {
    fn  string          // filename
    db  *leveldb.DB     // LevelDB instance
}

// Writes go through a batch:
func (db *Database) Put(key []byte, value []byte) error {
    return db.db.Put(key, value, nil)
}

// LevelDB handles:
// - Write-ahead log (WAL)
// - Memtable → SSTable compaction
// - Bloom filters for lookups
// - LRU cache for frequently accessed data
```

Geth relies on LevelDB's LSM-tree:
- Writes go to WAL + memtable
- Background compaction merges SSTables
- Read amplification from multiple levels
- Good for write-heavy workloads
- Database grows over time, requires periodic pruning

**Paprika — Memory-mapped pages with CoW:**

```csharp
// Store/PagedDb.cs
public sealed class PagedDb : IPageResolver, IDb, IDisposable
{
    private readonly IPageManager _manager;  // mmap or native memory
    private readonly RootPage[] _roots;      // history for reorgs

    // Two factory methods:
    public static PagedDb NativeMemoryDb(long size, byte historyDepth = 2);
    public static PagedDb MemoryMappedDb(long size, byte historyDepth,
                                          string directory, bool flushToDisk = true);

    // ACID commit modes:
    // FlushDataOnly: atomic but last write not durable (fast)
    // FlushDataAndRoot: atomic + durable (two FSYNC calls)
}

// Store/PageManagers/MemoryMappedPageManager.cs
// - Direct pointer arithmetic for page access
// - MSYNC + FSYNC for durability
// - No write-ahead log needed (CoW provides atomicity)
// - No compaction needed (page reuse via abandoned pages)
```

Paprika's approach:
- Pages are **directly memory-mapped** — no serialization/deserialization overhead
- **Copy-on-Write** provides atomicity without a WAL
- **Page reuse** via abandoned page tracking — no compaction needed
- Root page rotation provides **instant rollback** for reorgs
- No LSM-tree overhead (no write/read amplification from levels)

---

## 6. Concurrency Model

**Geth:**

```go
// core/state/statedb.go — uses mutex for state access
type StateDB struct {
    // ...
    // Each stateObject has its own mutex
    // StateDB itself uses journaling for atomic rollback
}

// trie/database.go — uses sync.RWMutex
type Database struct {
    lock     sync.RWMutex
    dirties  map[common.Hash]*cachedNode
    // ...
}
```

Geth uses:
- **Mutexes** (sync.Mutex, sync.RWMutex) for concurrent access
- **Journaling** for EVM-level rollback (SSTORE reverts on failed transactions)
- **Snapshot layers** for fast state reads (avoiding trie traversal)

**Paprika:**

```csharp
// Chain/Blockchain.cs
public class Blockchain : IAsyncDisposable
{
    private readonly object _blockLock = new();  // only for block management
    // Readers are fully lock-free via CoW
    // Single writer at a time (sufficient due to Blockchain buffering)

    // Async flusher via Channel:
    private readonly Channel<FinalizationAction> _finalizedChannel;
}

// Store/PagedDb.cs
// ReadOnlyBatch: lock-free concurrent readers
// Batch (write): single writer, copies pages on write
```

Paprika uses:
- **Copy-on-Write** — readers never block, writers copy pages before modifying
- **Lock-free reads** — multiple concurrent readers see consistent snapshots
- **Single writer** — one write batch at a time (Blockchain queues finalized blocks)
- **Channel-based async flushing** — finalized blocks are flushed asynchronously
- **No mutexes on the hot read path**

---

## 7. Merkle Root Hash Computation

**Geth:**

```go
// trie/trie.go
func (t *Trie) Hash() common.Hash {
    // Recursively hash all dirty nodes
    // Each node: RLP-encode children → Keccak256
    // Cached: clean nodes retain their hash
    hash, cached := t.hashRoot()
    t.root = cached  // replace with hashed version
    return hash
}

// trie/hasher.go
type hasher struct {
    // Hashes nodes bottom-up
    // If RLP(node) < 32 bytes, inline it
    // Otherwise, store hash reference
}
```

Geth computes Merkle hashes:
- **On demand** when `Hash()` or `Commit()` is called
- **Recursively** from dirty nodes upward
- Nodes are RLP-encoded inline, and if ≥32 bytes, replaced with `keccak256(rlp)` references
- Each account's storage trie is hashed independently
- Results cached in the node structure itself

**Paprika:**

```csharp
// Merkle/ComputeMerkleBehavior.cs
public class ComputeMerkleBehavior : IPreCommitBehavior
{
    // Runs as a pre-commit hook when a block is committed
    // Sequential pipeline:
    // 1. Process all SSTORE operations → build/update storage Merkle nodes
    // 2. Process all state modifications → build/update state Merkle nodes
    // 3. Calculate storage root hashes (PARALLEL per account)
    // 4. Calculate state root hash

    public Keccak BeforeCommit(ICommit commit, CacheBudget budget)
    {
        // Step 1: Visit storage operations
        VisitStorage(commit);

        // Step 2: Visit state operations
        VisitState(commit);

        // Step 3: Calculate storage roots (parallel)
        Parallel.ForEach(accountsWithStorage, account => {
            var storageRoot = CalculateStorageRoot(account, commit);
            commit.SetStorageRoot(account, storageRoot);
        });

        // Step 4: Calculate state root
        return CalculateStateRoot(commit);
    }
}

// Key optimization: RLP Memoization
// Branch node RLP is cached in memory, invalidated on dirty path marking
// This avoids re-fetching and re-encoding unchanged subtrees
```

Paprika computes Merkle hashes:
- As a **pre-commit hook** — only when the block is being committed
- **Merkle nodes stored as regular data** (DataType.Merkle) — no separate tree
- **Parallel** storage root computation across accounts
- **RLP memoization** — branch node RLP cached in memory, invalidated on dirty paths
- RLP only used for Merkle computation, **never for data storage**

---

## 8. Account Encoding

**Geth — Standard RLP:**

```go
// core/types/state_account.go
type StateAccount struct {
    Nonce    uint64
    Balance  *uint256.Int
    Root     common.Hash       // 32 bytes always
    CodeHash []byte            // 32 bytes always
}

// Encoded via standard RLP:
// [nonce, balance, storageRoot, codeHash]
// Always includes all 4 fields
// Root and CodeHash are always 32 bytes each
```

Minimum encoded size: ~70+ bytes (even for empty accounts with zero balance).

**Paprika — Dense/Big dual encoding:**

```csharp
// Account.cs
public Span<byte> WriteTo(Span<byte> destination)
{
    if (Balance <= MaxDenseBalance && Nonce <= MaxDenseNonce)
    {
        // DENSE encoding (1-byte preamble):
        // Preamble byte:
        //   bit 7: dense flag (1)
        //   bits 4-5: nonce length (0-3 bytes)
        //   bits 0-3: balance length (0-15 bytes)
        //   bit 6: codeHash/storageRoot exist flag
        // If no codeHash/storageRoot: just preamble + balance + nonce
        // As few as 1 byte for a zero-balance, zero-nonce EOA!
    }
    else
    {
        // BIG encoding (2-byte preamble):
        // byte 0: balance length
        // byte 1: nonce length
        // Followed by balance + nonce + codeHash + storageRoot
    }
}
```

Paprika's encoding is **much more compact**:
- Empty EOA: as little as **1 byte** (just preamble)
- Typical EOA (small balance, small nonce): **3-10 bytes**
- Contract with storage: still saves bytes by omitting default codeHash/storageRoot
- Uses **SIMD (Vector256)** to check if codeHash/storageRoot are default values

---

## 9. Block & State Management

**Geth:**

```go
// core/blockchain.go
type BlockChain struct {
    db            ethdb.Database
    stateCache    state.Database      // trie caching
    currentBlock  atomic.Pointer[types.Header]
    // ...
}

// Processing a block:
func (bc *BlockChain) insertChain(chain types.Blocks) error {
    for _, block := range chain {
        // 1. Validate block header
        // 2. Create StateDB from parent state root
        statedb, _ := state.New(parent.Root, bc.stateCache)

        // 3. Execute all transactions via EVM
        receipts, _ := bc.processor.Process(block, statedb)

        // 4. Validate state root matches
        root := statedb.IntermediateRoot(true)
        if root != block.Root() { return error }

        // 5. Commit state to trie database
        statedb.Commit(block.NumberU64())
    }
}
```

Geth processes blocks by:
1. Creating a fresh `StateDB` from the parent state root
2. Executing each transaction through the EVM
3. Computing intermediate state root to validate
4. Committing dirty state objects to the trie database

**Paprika:**

```csharp
// Chain/Blockchain.cs
public class Blockchain : IAsyncDisposable
{
    // Start a new block (can be called in parallel for different blocks!)
    public IWorldState StartNew(Keccak parentHash, Keccak blockHash,
                                 uint blockNumber)
    {
        // Creates a new block state pointing to parent
        // Changes are accumulated in memory
        // Multiple blocks can share the same parent (for parallel NewPayload)
    }

    // Finalize a block
    public void Finalize(Keccak blockHash)
    {
        // Moves block data to the finalization channel
        // Async flusher writes to PagedDb
        // Old blocks beyond finalization are discarded
    }

    // Reading state: walks block chain upward to find data
    // block3 → block2 → block1 → PagedDb (finalized)
}
```

Key differences:
- Paprika **natively supports parallel block building** (multiple `StartNew` on same parent)
- State reads **walk the block chain** upward — no need to rebuild state from root
- Finalization is **async** — flushed in background via Channel
- **No EVM** — Paprika receives already-computed state changes

---

## 10. Reorg (Reorganization) Handling

**Geth:**

```go
// core/blockchain.go
func (bc *BlockChain) reorg(oldHead, newHead *types.Header) error {
    // Walk back to common ancestor
    // Re-execute blocks on the new chain
    // Update canonical chain pointers
    // Re-inject old transactions back to txpool
}
```

Geth handles reorgs by:
- Finding the common ancestor block
- Unwinding the old chain (re-injecting transactions)
- Replaying the new chain from the common ancestor
- Requires full re-execution of blocks

**Paprika:**

```csharp
// Chain/Blockchain.cs — reorgs are trivial
// Since blocks are in-memory and point to parents:
// - Just change which block hash is considered "head"
// - Old branches are naturally garbage collected

// Store/PagedDb.cs — root page rotation
private readonly byte _historyDepth;
private readonly RootPage[] _roots;

// For deep reorgs (below finalization):
// Root pages rotate through history
// Rolling back = pointing to an older root page
// No re-execution needed for the PagedDb layer
```

Paprika's reorg handling:
- **In-memory blocks**: just switch the head pointer — no re-execution
- **PagedDb**: root page history allows instant rollback to any point within `historyDepth`
- No transaction re-injection needed (Paprika doesn't manage txpool)

---

## 11. Performance Characteristics

| Metric | Geth | Paprika |
|--------|------|---------|
| **State read** | Hash lookup in LevelDB + RLP decode | Direct pointer dereference from mmap + SIMD scan |
| **State write** | Journal → Trie → LevelDB batch write | In-memory block → async flush to mmap pages |
| **Merkle hash** | Recursive node hashing on commit | Pre-commit hook with parallel storage roots |
| **Disk I/O** | LSM-tree compaction, WAL, bloom filters | Memory-mapped pages, no compaction |
| **Memory usage** | Node cache + state cache + snapshot layers | Fixed mmap region + in-memory block buffer |
| **Reorg cost** | Full block re-execution | Pointer switch (in-memory) or root rotation (PagedDb) |
| **Benchmarked speed** | ~100-300 blocks/s (varies by hardware) | ~464-772 blocks/s (50M accounts, in-memory) |

---

## 12. Key Design Philosophy Differences

### Geth: General-Purpose Correctness
- Follows the Ethereum specification faithfully
- Uses standard data structures (MPT, RLP, LevelDB)
- Prioritizes compatibility and safety over raw performance
- Modular design to support multiple backends and protocols

### Paprika: Performance-First Storage
- Completely rethinks state storage from the ground up
- Uses hardware-aware optimizations (SIMD, memory-mapped I/O, page alignment)
- Zero-allocation design with `ref struct`, `unsafe`, `[SkipLocalsInit]`
- Treats the Merkle trie as a **computed overlay**, not the primary storage structure
- Inspired by database internals (PostgreSQL page layout, LMDB's CoW)

---

## 13. What Paprika Does NOT Do (That Geth Does)

| Capability | Geth | Paprika |
|-----------|------|---------|
| P2P Networking | Full devp2p stack | No |
| EVM Execution | Full interpreter + JIT | No |
| Transaction Pool | Priority queue with eviction | No |
| Consensus | Engine API + Clique + Ethash | No |
| JSON-RPC Server | Full implementation | No |
| Block Validation | Header + body + state | No |
| Account Management | Keystore, signing | No |
| Light Client | LES protocol | No |
| Snap Sync | Full implementation | Partial (import support) |
| Archive Mode | Full historical state | Configurable history depth |

---

## 14. Summary

**Paprika** is a laser-focused state storage engine that reimagines how Ethereum state should be persisted and queried. It abandons the traditional `Trie → LevelDB` stack in favor of memory-mapped pages with SIMD-optimized in-page search, Copy-on-Write concurrency, and async finalization.

**Geth** is a complete Ethereum client where state storage is just one component among many. It uses the well-understood `StateDB → MPT → LevelDB` stack, prioritizing correctness and compatibility.

The relationship: **Paprika could replace the bottom layers of a client like Nethermind** (equivalent to replacing geth's `trie` + `ethdb` packages) while everything above (EVM, networking, consensus) remains unchanged.
