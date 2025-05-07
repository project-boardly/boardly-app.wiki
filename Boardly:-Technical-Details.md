# 📜 Boardly Technical Details

---

## 🛡 Encryption
Boardly uses [Lit Protocol](https://developer.litprotocol.com/resources/how-it-works) to implement advanced encryption and decryption mechanisms.  
This system allows **content to be securely encrypted**, with decryption restricted based on dynamic **access control conditions** using both **on-chain** and **off-chain data**. 

Supported access control mechanisms include:
- **Sign-In with Ethereum (SIWE)**: Verifies ownership of a wallet via cryptographic signatures.
- **Follow System**: Grants access based on social interactions (e.g., following a Universal Profile).
- **Custom Access Control Conditions**: Allows developers to define bespoke logic using smart contract data, token holdings, and more.

### 🔑 Using Decryption Key for Universal Profile
> Currently, Lit Protocol has limited support for smart contract wallets, which necessitates a custom approach for Boardly.

Here’s how Boardly handles this:
1. Generates a new **Ephemeral Externally Owned Account (EoA)** based on the user's cryptographic signature.
2. Requests the EoA to obtain `DECRYPT` permission scoped to the **Universal Profile** of the user.
3. Establishes a **SIWE session** with resource parameters embedding the Universal Profile address.
4. **Access control conditions** encode these parameters, enabling selective content decryption based on profile conditions.

This approach ensures:
- Fine-grained content access tied to users’ Universal Profiles.
- Flexibility to incorporate evolving access logic, including token ownership or social graph connections.
- A path forward while waiting for **Lit Protocol** to support **smart contract wallets** natively.

---

## 🖊 Content Editing
Boardly integrates the powerful [TipTap Editor](https://tiptap.dev), a flexible, open-source rich text editor built on **ProseMirror**.

Key features:
- **Custom Node Extensions**: Support for embedding dynamic components such as NFT previews, charts, and interactive elements.
- **Developer-friendly APIs**: Simplifies building tailored editing experiences.
- **Modularity**: Developers can create custom commands, keymaps, and UI controls to enhance user experience.
- **Performance**: Optimized for handling large documents and real-time collaboration scenarios.

Planned enhancements:
- **Drag-and-drop support** for media, NFTs, and interactive elements.
- **Nested mini-apps** integration to add features like comments, polls, and reactions inside content sections.

---

## 🖥 Grid Integration
Boardly connects with the **Grid ecosystem** using `up-provider`, which serves as the integration layer to the underlying platform.

Current and upcoming features:
- Seamless connection of Boardly mini-apps to the **Grid**, facilitating a unified user experience.
- Plans to extend functionality to enable mini-apps to run **outside the Grid**, unlocking new use cases such as:
  - **Cross-platform embedding** of content blocks.
  - Support for **decentralized commenting systems**.
- **Nested mini-app architecture** to allow embedding one mini-app within another, promoting modular design and composability.

---

## 📦 Data Persistence
Boardly ensures **robust, decentralized content storage** by leveraging:
- **IPFS (InterPlanetary File System)** to store every content section alongside its **access control conditions**.
- An **array (`BoardlyContent[]`) maintained within the Universal Profile**, acting as a **pointer list** to stored IPFS hashes.

Advantages:
- Decentralized and tamper-resistant storage.
- Efficient retrieval of individual sections via their unique **IPFS content identifiers (CIDs)**.
- Flexibility to update access control without modifying underlying content.

---

### 🔍 Developer Notes
- **Encryption Workaround**: The use of an Ephemeral EoA is a **temporary strategy** until **Lit Protocol** supports direct decryption using **smart contract wallets** (Universal Profiles).
- **Content Management**: Consider implementing a **versioning system** for IPFS-stored content to handle updates and rollbacks gracefully.
- **Security Best Practices**:
  - Use secure key management practices for ephemeral EoA keys.
  - Implement robust validation of access control conditions before encryption/decryption.
- **Scalability**:
  - Evaluate caching strategies for frequently accessed IPFS data.
  - Monitor performance of `up-provider` integration under high concurrency.
