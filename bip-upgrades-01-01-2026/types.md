# 1. Standards-track BIPs

These BIPs define technical behavior that software must follow if it wants to interoperate with other Bitcoin implementations. They are the "this is how we do it if we want to work together" documents.

They can specify behavior at several layers:

## a) Consensus protocol

Rules that determine what counts as valid Bitcoin.

- What makes a transaction valid
- What makes a block valid
- How the set of consensus rules looks before and after a soft fork or hard fork

The mechanisms for deploying soft and hard forks are usually in Process BIPs. Standards-track consensus BIPs define the rules themselves.

**Examples:** P2SH (BIP 16), SegWit (BIP 141), Taproot (BIPs 341,342)

## b) P2P (node-to-node) network protocol

Rules for how nodes communicate with each other.

- Message formats
- Version negotiation
- Relay behavior and capabilities

**Examples:** version and verack messages, compact block relay, addr / addrv2 messages

When two nodes connect, they start with:

1. Node A sends a version message to Node B.
   That version Message includes things like:
   - protocol version
   - service bits (what features it supports)
   - user agent string (example: /Satoshi:27.0.0/ or /BitcoinKnots:27.0.0/)
   - best block height it knows

2. Node B looks at that info and, if it is happy, replies with verack (version acknowledged).

3. B then sends its own version, A sends verack, and now they are fully connected.

## c) API / RPC protocol

Rules for how other programs interact with a Bitcoin node implementation, such as Bitcoin Core.

- RPC method names
- Request and response formats
- What each call is supposed to do

**Examples:** getblocktemplate (BIP 22 / 23), RPCs that create, finalize, and inspect PSBTs

**Quick PSBT definition:**
PSBT stands for Partially Signed Bitcoin Transaction. It is a standard format for transmitting unsigned or partially signed transactions between wallets and tools, enabling multiple devices or people to collaborate safely on creating and signing a transaction.

**Example:** Coinkite (Coldcard) is a company that relies heavily on PSBT, using it to move unsigned and partially signed transactions between wallet software and the hardware wallet for secure signing.

## d) Application-level standards

Standards that affect interoperability above the node level, such as wallets and tooling.

- Address formats
- Transaction construction conventions
- Wallet derivation schemes

**Examples:** Bech32 and Bech32m addresses (BIP 173, BIP 350), descriptor formats, HD wallet conventions
(BIP 32 is classified as Informational, but widely treated as a de facto standard.)

### Key nuance for Standards-track BIP

They describe things that implementations must agree on to avoid breaking interoperability.

They are not automatically mandatory; they only matter if:

- Implementations choose to follow them, and
- Users actually run those implementations.

---

# 2. Informational BIPs

These BIPs are about documenting and explaining, not defining behavior anyone must follow.

They may:

- Describe a design or concept
- Record rationale, trade-offs, or historical context
- Provide guidance or background information

**Important properties:**

- They do not define a standard.
- They do not require consensus.
- They can be freely ignored.

Some become influential in practice; many are simply references.

**A useful mental model:**

"This explains something. You may learn from it or ignore it."

---

# 3. Process BIPs

These BIPs describe processes around Bitcoin, not Bitcoin's protocol rules. They are about coordination, not validation.

They typically cover:

- The BIP process itself
  - Numbering, statuses, editor responsibilities
- Deployment and coordination mechanisms
  - For example, frameworks for how soft forks are deployed
- Other meta-level workflow rules

**Key nuance:**

Process BIPs apply to people and projects, not directly to blocks or transactions.

They rely on rough social consensus among participants.

The Bitcoin network does not enforce Process BIPs; people follow them because they are useful and, in practice, treat them as more than suggestions, which enables coordination.
