# HJERC20 代币系统 - 区块链全栈应用

![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)
![Solidity](https://img.shields.io/badge/Solidity-%3E%3D0.8.20-informational)
![Node.js](https://img.shields.io/badge/Node.js-%3E%3D18.x-green)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-%3E%3D3.2.0-brightgreen)

> 基于 ERC20 代币标准开发的区块链全栈应用，整合了智能合约开发、前端交互界面与后端服务三大核心模块。

## 📋 目录

- [项目概述](#项目概述)
- [核心价值](#核心价值)
- [项目架构与技术栈](#项目架构与技术栈)
- [前置准备工作](#前置准备工作)
- [项目启动全流程](#项目启动全流程)
- [核心功能说明](#核心功能说明)
- [常见问题与解决方案](#常见问题与解决方案)
- [项目扩展与优化建议](#项目扩展与优化建议)
- [致谢与参考资料](#致谢与参考资料)

---

## 📖 项目概述

本项目是基于 ERC20 代币标准开发的区块链全栈应用，整合了智能合约开发、前端交互界面与后端服务三大核心模块。通过该应用可实现代币的铸造、转账、授权、销毁等完整功能，支持 Web 端用户直接操作与后端接口调用，适用于区块链技术学习、课程大作业及基础代币系统开发场景。

### 核心价值

- ✅ **完整覆盖区块链应用开发全流程**：合约编写 → 编译部署 → 前端交互 → 后端集成
- ✅ **遵循 ERC20 代币标准**：保证与主流钱包、交易所的兼容性
- ✅ **提供清晰的代码结构与操作步骤**：便于二次开发与功能扩展

---

## 🏗️ 项目架构与技术栈

### 项目目录结构

```
Blockchain/
├── my-first-dapp/              # 前端交互与合约开发模块
│   ├── packages/
│   │   ├── hardhat/            # 合约编译、部署核心目录
│   │   │   ├── contracts/      # Solidity 合约源文件
│   │   │   ├── deploy/         # 部署脚本（如 01_deploy_HJ_ERC20.ts）
│   │   │   ├── .env            # 环境变量配置（私钥、RPC 等）
│   │   │   └── hardhat.config.ts # Hardhat 配置文件
│   │   └── nextjs/             # 前端界面（Next.js 框架）
│   │       ├── components/     # 页面组件（钱包连接、代币操作等）
│   │       ├── contracts/      # 合约 ABI 与地址配置
│   │       └── pages/          # 前端页面（首页、交易记录等）
├── spring-boot-web3j/          # 后端服务模块（Spring Boot + Web3j）
│   ├── src/main/java/          # Java 源代码（接口、合约交互等）
│   ├── src/main/resources/     # 资源文件（合约 ABI）
│   └── build.gradle            # 构建配置文件
└── README.md                   # 项目说明文档
```

### 核心技术栈

| 模块 | 核心技术/工具 | 版本要求 | 功能说明 |
|------|--------------|---------|---------|
| **智能合约** | Solidity、Hardhat、Ethers.js | Solidity ≥0.8.20<br>Hardhat ≥2.22.0 | 合约编写、编译、部署与测试 |
| **前端界面** | Next.js、React、Viem、Wagmi | Node.js ≥18.x<br>Next.js ≥15.x | 钱包连接、代币操作、交易展示 |
| **后端服务** | Spring Boot、Web3j、Java | Java ≥11<br>Spring Boot ≥3.2.0 | 提供 API 接口，实现后端与区块链交互 |
| **开发工具** | Git、GitHub、Maven、Yarn | 最新稳定版 | 版本控制、依赖管理、项目构建 |
| **测试网络** | Potos Testnet | - | 合约部署与功能测试环境 |

---

## 🔧 前置准备工作

### 3.1 环境安装

#### 1. Node.js 与 Yarn

- **下载地址**：[Node.js 官网](https://nodejs.org/)（选择 LTS 版本，v18+ 推荐）
- **安装 Yarn**：
  ```bash
  npm install -g yarn
  ```

#### 2. Java 与 Maven

- **Java 下载**：[Oracle JDK 官网](https://www.oracle.com/java/technologies/downloads/)（JDK 11+）
- **Maven 配置**：Spring Boot 项目默认集成，无需单独安装

#### 3. Git 工具

- **下载地址**：[Git 官网](https://git-scm.com/)
- **配置用户信息**：
  ```bash
  git config --global user.name "你的名字"
  git config --global user.email "你的邮箱"
  ```

#### 4. MetaMask 钱包

- **安装方式**：浏览器插件商店搜索"MetaMask"（支持 Chrome、Edge 等）

### 3.2 钱包与网络配置

#### 1. 创建/导入钱包

- **新用户**：安装后按提示创建钱包，务必备份助记词（丢失无法找回资产）
- **老用户**：通过助记词或私钥导入钱包

#### 2. 添加 Potos Testnet 网络

1. 打开 MetaMask → 点击网络选择框 → 选择"添加网络"
2. 输入网络信息：
   - **网络名称**：Potos Testnet
   - **RPC URL**：`https://rpc-testnet.potos.hk`
   - **链 ID**：待定（可通过网络文档查询最新链 ID）
   - **货币符号**：POT
   - **区块浏览器 URL**：根据网络提供的地址填写

#### 3. 获取测试网代币

通过 Potos Testnet 水龙头获取 POT 代币（用于支付合约部署与交易 Gas 费用）。水龙头地址需参考网络官方文档或课程提供的资源。

---

## 🚀 项目启动全流程

### 4.1 项目克隆与仓库配置

```bash
# 1. 克隆远程仓库到本地
git clone https://github.com/Dracarys6/Blockchain.git
cd Blockchain

# 2. （可选）若存在嵌套仓库警告，清理并重新配置
git rm --cached my-first-dapp
git rm --cached spring-boot-web3j
# 如需添加为子模块，执行：git submodule add 仓库地址 目录名
```

### 4.2 智能合约部署（Hardhat）

#### 4.2.1 进入合约目录并安装依赖

```bash
cd my-first-dapp/packages/hardhat
yarn install
```

#### 4.2.2 配置环境变量

1. 在 `hardhat` 目录下创建 `.env` 文件：
   ```bash
   touch .env
   ```

2. 编辑 `.env` 文件，添加以下内容（替换为你的信息）：
   ```env
   # 钱包私钥（MetaMask 中导出，用于部署合约）
   PRIVATE_KEY=0x你的钱包私钥（长度64位的十六进制字符串）
   
   # Potos Testnet RPC 地址
   RPC_URL=https://rpc-testnet.potos.hk
   
   # 合约部署标签（与部署脚本一致）
   DEPLOY_TAG=ERC20HJ202330550431
   ```

#### 4.2.3 编译合约

```bash
npx hardhat compile
```

> 💡 **提示**：编译成功后，会在 `artifacts` 目录下生成合约 ABI 和字节码文件，前端与后端将通过 ABI 与合约交互。

#### 4.2.4 部署合约到测试网

```bash
yarn deploy --tags $DEPLOY_TAG
# 或直接指定标签：yarn deploy --tags ERC20HJ202330550431
```

> ⚠️ **重要**：部署成功后，务必记录输出的合约地址（如：`0x965A01d39A9835d2B7e9e53bDc5C8501B962e8a3`），后续前端和后端配置需使用该地址。

### 4.3 前端界面启动（Next.js）

#### 4.3.1 配置合约地址

进入前端目录，修改合约地址配置文件（通常在 `my-first-dapp/packages/nextjs/contracts/deployedContracts.ts`），确保文件中的合约地址与部署成功的地址一致。

#### 4.3.2 安装依赖并启动服务

```bash
# 进入前端目录
cd ../nextjs

# 安装依赖
yarn install

# 启动开发服务器
yarn dev
```

> 💡 **提示**：启动成功后，终端会显示访问地址（默认：`http://localhost:3000`），在浏览器中打开该地址，连接 MetaMask 钱包即可使用前端功能。

### 4.4 后端服务启动（Spring Boot + Web3j）

#### 4.4.1 配置合约信息

1. 将合约编译生成的 ABI 文件（通常为 `HJERC20.json`）复制到后端项目的 `src/main/resources/contracts` 目录下。

2. 修改后端配置文件（如 `application.properties` 或 `application.yml`），添加合约地址和 RPC 配置：
   ```properties
   # 区块链 RPC 配置
   web3j.client-address=https://rpc-testnet.potos.hk
   
   # 合约配置
   contract.hjerc20.address=0x965A01d39A9835d2B7e9e53bDc5C8501B962e8a3
   contract.hjerc20.abi-path=contracts/HJERC20.json
   ```

#### 4.4.2 编译并启动后端服务

```bash
# 进入后端目录
cd ../../../spring-boot-web3j

# 编译项目（Maven）
mvn clean package

# 启动服务
java -jar target/spring-boot-web3j-1.0-SNAPSHOT.jar
```

> 💡 **提示**：后端服务默认运行在 `http://localhost:8080`，可通过 Postman 或前端调用后端 API 实现合约交互。

---

## ⚙️ 核心功能说明

### 5.1 智能合约核心功能（HJERC20.sol）

| 函数名 | 参数 | 功能说明 | 调用条件 |
|--------|------|---------|---------|
| `name()` | 无 | 查询代币名称（如 HJToken） | 公开可读，无需授权 |
| `symbol()` | 无 | 查询代币符号（如 HJT） | 公开可读，无需授权 |
| `decimals()` | 无 | 查询代币小数位（默认 18 位） | 公开可读，无需授权 |
| `totalSupply()` | 无 | 查询代币总发行量 | 公开可读，无需授权 |
| `balanceOf(address _owner)` | `_owner`：查询地址 | 查询指定地址的代币余额 | 公开可读，无需授权 |
| `transfer(address _to, uint256 _value)` | `_to`：接收地址<br>`_value`：转账数量 | 从调用者地址向 `_to` 转账 | 调用者余额 ≥ 转账数量 |
| `approve(address _spender, uint256 _value)` | `_spender`：授权地址<br>`_value`：授权额度 | 授权 `_spender` 可操作调用者的代币 | `_spender` 不为零地址 |
| `transferFrom(address _from, address _to, uint256 _value)` | `_from`：转出地址<br>`_to`：接收地址<br>`_value`：转账数量 | 代 `_from` 向 `_to` 转账（需先授权） | `_from` 余额 ≥ 转账数量<br>授权额度 ≥ 转账数量 |
| `mint(uint256 _value)` | `_value`：铸造数量 | 向调用者地址铸造代币，增加总供给 | 无额外条件（可根据需求添加权限控制） |
| `burn(uint256 _value)` | `_value`：销毁数量 | 从调用者地址销毁代币，减少总供给 | 调用者余额 ≥ 销毁数量 |

### 5.2 前端核心功能

- 🔗 **钱包连接**：支持 MetaMask 钱包连接，自动获取当前地址与余额
- 📊 **代币信息展示**：显示代币名称、符号、总供给、当前地址余额等信息
- 💸 **代币操作**：
  - 普通转账：输入接收地址和数量，发起 `transfer` 交易
  - 授权与代转账：先执行 `approve` 授权，再通过 `transferFrom` 代他人转账
  - 铸造与销毁：调用 `mint` 和 `burn` 函数（需注意权限）
- 📜 **交易记录查询**：展示当前地址的转账、铸造、销毁等交易记录及状态

### 5.3 后端核心 API 示例

| 接口路径 | 请求方式 | 参数 | 功能说明 |
|---------|---------|------|---------|
| `/api/token/info` | GET | 无 | 获取代币基本信息（名称、符号、总供给） |
| `/api/token/balance/{address}` | GET | `address`：查询地址 | 查询指定地址的代币余额 |
| `/api/token/mint` | POST | `value`：铸造数量 | 调用 `mint` 函数铸造代币（需配置管理员私钥） |
| `/api/token/transfer` | POST | `to`：接收地址<br>`value`：转账数量 | 发起代币转账交易 |

---

## ❓ 常见问题与解决方案

### 6.1 合约部署相关问题

#### 问题：部署时提示"expected 0 constructor arguments, got 1"

**解决方案**：检查部署脚本（`01_deploy_HJ_ERC20.ts`）中的 `args` 参数，当前合约无构造函数，需将 `args` 设为空数组 `args: []`

#### 问题："Temporary failure resolving 'rpc-testnet.potos.hk'"

**解决方案**：检查网络连接，确认 RPC 地址是否正确，或更换为其他可用的测试网 RPC

#### 问题：部署交易被回滚，提示"out of gas"

**解决方案**：在部署脚本中增加 gas 限制配置，或提高交易的 Gas Price

### 6.2 前端交互相关问题

#### 问题：钱包连接后无法获取余额

**解决方案**：确认前端配置的合约地址正确，网络已切换到 Potos Testnet，合约已成功部署

#### 问题：调用 `transferFrom` 时提示"insufficient allowance"

**解决方案**：先执行 `approve` 授权操作，确保授权额度大于等于代转账数量

#### 问题：前端启动后访问无反应，端口 3000 被占用

**解决方案**：关闭占用 3000 端口的进程，或通过 `yarn dev -p 3001` 更换端口启动

### 6.3 后端服务相关问题

#### 问题：后端启动时提示"合约 ABI 文件未找到"

**解决方案**：确认 ABI 文件已放置到指定资源目录，配置文件中的 `abi-path` 路径正确

#### 问题：调用 API 时提示"RPC Request failed"

**解决方案**：检查后端配置的 RPC 地址是否可用，网络连接正常，私钥配置正确

---

## 🔮 项目扩展与优化建议

### 7.1 功能扩展

- 🔐 **权限控制**：为 `mint` 和 `burn` 函数添加管理员权限，仅指定地址可执行（通过 Ownable 合约实现）
- 💾 **交易记录持久化**：后端连接数据库，将交易记录存储到 MySQL 或 MongoDB 中，支持历史记录查询
- 🔌 **多钱包支持**：除 MetaMask 外，增加 WalletConnect 等多钱包连接方式
- 🎨 **前端优化**：添加交易加载动画、错误提示弹窗、响应式布局适配移动端

### 7.2 安全优化

- 🔑 **私钥管理**：后端避免硬编码私钥，通过环境变量或加密配置文件存储
- ✅ **输入校验**：前端和后端对地址、数量等参数进行严格校验，防止无效交易
- ⛽ **Gas 优化**：合约中通过精简代码、合理使用 mapping 等方式减少 Gas 消耗

---

## 🙏 致谢与参考资料

### 致谢

感谢课程老师的指导，以及以下开源社区提供的技术支持：

- [Solidity 官方文档](https://docs.soliditylang.org/)
- [Hardhat 开发指南](https://hardhat.org/docs)
- [Web3j 官方文档](https://docs.web3j.io/)
- [Next.js 框架文档](https://nextjs.org/docs)

### 许可证

本项目基于 Apache 2.0 许可证开源，详见 LICENSE 文件。

### 联系方式

- **项目维护者**：Dracarys
- **GitHub 仓库**：[https://github.com/Dracarys6/Blockchain](https://github.com/Dracarys6/Blockchain)

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给个 Star！⭐**

</div>
