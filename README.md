# Web3 图解学习路径 (Web3 Graphic Illustrated Learning Path)

欢迎来到 Web3 图解学习系列！这是一个专为初学者设计的循序渐进的学习路径，旨在通过可视化的方式帮助你理解 Web3 核心概念、底层架构以及应用开发。

本仓库包含了一系列深入浅出的图解 PDF 文档，请按照以下顺序进行学习：

## 📚 学习路线图 (Learning Roadmap)

### 第一阶段：起源与基础 (Origin & Fundamentals)
理解区块链的诞生背景、核心理念以及共识机制。

1.  **[[01] 比特币白皮书解析_信任机器的蓝图.pdf](./pdf/比特币白皮书解析_信任机器的蓝图.pdf)**
    *   **内容简介**: 一切的起点。详细解析中本聪的比特币白皮书，理解去中心化信任和区块链的基本形态。
    *   **核心知识点**: 区块链结构、UTXO、去中心化账本。
    *   🔗 **Reference**: [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)

2.  **[[02] PoW_PoS_PoH_Unpacked.pdf](./pdf/PoW_PoS_PoH_Unpacked.pdf)**
    *   **内容简介**: 共识机制是区块链的心脏。图解工作量证明 (PoW)、权益证明 (PoS) 以及历史证明 (PoH) 的工作原理。
    *   **核心知识点**: 共识算法、网络安全、Sybil 攻击防护。
    *   🔗 **Reference**: [Vitalik's PoS FAQ](https://vitalik.eth.limo/general/2017/12/31/pos_faq.html#what-is-proof-of-stake)

3.  **[[03] 公链三国_演进与取舍.pdf](./pdf/公链三国_演进与取舍.pdf)**
    *   **内容简介**: 纵览公链的发展历史，分析不同公链架构在"不可能三角"（安全性、去中心化、可扩展性）中的取舍。
    *   **核心知识点**: 公链演进历史、Layer 1 竞争格局、架构权衡。
    *   🔗 **Reference**: [Ethereum Whitepaper](https://ethereum.org/en/whitepaper/)

### 第二阶段：智能合约与以太坊 (Smart Contracts & Ethereum)
深入以太坊生态，学习可编程区块链的核心。

4.  **[[04] Smart_Contracts_Code_and_Law.pdf](./pdf/Smart_Contracts_Code_and_Law.pdf)**
    *   **内容简介**: 介绍智能合约的概念，代码即法律 (Code is Law) 的含义及其运行逻辑。
    *   **核心知识点**: 智能合约基础、不可篡改性、自动执行。
    *   🔗 **Reference**: [Ethereum Smart Contracts](https://ethereum.org/en/developers/docs/smart-contracts/)

5.  **[[05] EVM_完全解析.pdf](./pdf/EVM_完全解析.pdf)**
    *   **内容简介**: 深入以太坊虚拟机 (EVM) 内部，理解智能合约是如何被编译、部署和执行的。
    *   **核心知识点**: EVM 架构、Opcode、Gas 机制、内存与存储。
    *   🔗 **Reference**: [Ethereum Virtual Machine (EVM)](https://ethereum.org/en/developers/docs/evm/)

### 第三阶段：数字资产与代币标准 (Digital Assets & Token Standards)
了解链上资产的形态与演进。

6.  **[[06] Fungible_Non-Fungible_Tokens.pdf](./pdf/Fungible_Non-Fungible_Tokens.pdf)**
    *   **内容简介**: 全面解析同质化代币与非同质化代币的区别与应用。
    *   **核心知识点**: ERC-20, ERC-721, 代币经济学基础。
    *   🔗 **Official Specs**: [ERC-20](https://eips.ethereum.org/EIPS/eip-20), [ERC-721](https://eips.ethereum.org/EIPS/eip-721)

7.  **[[07] 721_to_7962_Asset_Evolution.pdf](./pdf/721_to_7962_Asset_Evolution.pdf)**
    *   **内容简介**: 资产协议的进阶演化史，从经典的 NFT 标准到更复杂的资产管理协议。
    *   **核心知识点**: ERC-1155, ERC-4907 (Rentable), ERC-3525 (SFT)。
    *   🔗 **Resources**: [Ethereum EIPs](https://github.com/ethereum/EIPs), [Ethereum ERCs](https://github.com/ethereum/ERCs)

### 第四阶段：应用架构与开发 (Application & Development)
学习如何构建去中心化应用 (DApp)。

8.  **[[08] DApp_Architecture_For_Programmers.pdf](./pdf/DApp_Architecture_For_Programmers.pdf)**
    *   **内容简介**: 专为程序员准备的 DApp 架构指南，对比 Web2 与 Web3 应用架构的区别。
    *   **核心知识点**: 前端与链交互、RPC 节点、钱包集成、去中心化存储。
    *   🔗 **Reference**: [Intro to Dapps](https://ethereum.org/en/developers/docs/dapps/)

### 第五阶段：去中心化金融 (DeFi)
探索 Web3 最重要的应用场景——DeFi。

9.  **[[09] DeFi_Core_Architecture.pdf](./pdf/DeFi_Core_Architecture.pdf)**
    *   **内容简介**: 全面解析 DeFi (Decentralized Finance) 的核心架构模块，如借贷、交易、稳定币等。
    *   **核心知识点**: DeFi 乐高、流动性池、AMM 基础。
    *   🔗 **Reference**: [AAVE Docs](https://docs.aave.com/)

10. **[[10] Uniswap_V2_Architecture_Deep_Dive.pdf](./pdf/Uniswap_V2_Architecture_Deep_Dive.pdf)**
    *   **内容简介**: Uniswap V2 架构深度剖析，理解 AMM (自动做市商) 的核心机制与实现。
    *   **核心知识点**: 恒定乘积公式、流动性提供、价格发现机制。
    *   🔗 **Reference**: [Uniswap V2 Core](https://github.com/Uniswap/v2-core)

11. **[[11] Uniswap_v3_Capital_Efficiency_Revolution.pdf](./pdf/Uniswap_v3_Capital_Efficiency_Revolution.pdf)**
    *   **内容简介**: 探索 Uniswap V3 如何通过集中流动性实现资本效率革命。
    *   **核心知识点**: 集中流动性概念、资本效率提升、V2 vs V3 对比。
    *   🔗 **Reference**: [Uniswap V3 Whitepaper](https://uniswap.org/whitepaper-v3.pdf)

12. **[[12] Uniswap_V3_Engineering_Deep_Dive.pdf](./pdf/Uniswap_V3_Engineering_Deep_Dive.pdf)**
    *   **内容简介**: 对 DeFi 龙头协议 Uniswap V3 的工程级深度剖析，适合进阶学习复杂合约设计。
    *   **核心知识点**: Tick 机制、NFT LP、数学原理、合约实现细节。

### 第六阶段：高性能公链与未来 (High Performance & Future)
了解超越传统 EVM 的新一代架构。

13. **[[13] Solana_性能新架构解析.pdf](./pdf/Solana_性能新架构解析.pdf)**
    *   **内容简介**: 深入解析高性能公链 Solana 的创新架构，如 POH 和并行执行模型。
    *   **核心知识点**: 历史证明、Sealevel 并行引擎、Gulf Stream。
    *   🔗 **Reference**: [Solana Whitepaper](https://solana.com/solana-whitepaper.pdf)

14. **[[14] Solana_PoH_如何化解拜占庭威胁.pdf](./pdf/Solana_PoH_如何化解拜占庭威胁.pdf)**
    *   **内容简介**: 深入探讨 Solana 的历史证明 (PoH) 机制如何解决分布式系统中的拜占庭将军问题。
    *   **核心知识点**: 拜占庭容错、PoH 时钟、共识优化。
    *   🔗 **Reference**: [Solana PoH Concepts](https://solana.com/docs/core/poh)

---

## 🚀 如何开始

建议按照标号 **[01]** 到 **[14]** 的顺序依次阅读。
本学习路径参考了 [Web3 2025 学习计划](https://polebug.github.io/2025/07/05/web3_2025/) 并结合了 GitHub 上高质量的开源图解资料。

祝学习愉快！
