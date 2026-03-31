# Azure China 21Vianet 跨租户 VNet Peering 操作指南

## 架构图

```mermaid
graph TB
    subgraph TenantA["租户A (tengma.partner.onmschina.cn)"]
        subgraph SubA["订阅 af1c9543-..."]
            subgraph RGA["rg-avd-haier-20260312"]
                subgraph VNetA["vnet-avd-haier<br/>10.60.0.0/16"]
                    SubnetA1["snet-avd-host<br/>10.60.1.0/24"]
                    SubnetA2["AADDS<br/>10.60.2.0/24"]
                    SubnetA3["snet-ad<br/>10.60.3.0/24"]
                    SubnetA4["snet-test<br/>10.60.10.0/24"]
                    VMA["vm-peering-test-a<br/>10.60.10.4"]
                end
            end
        end
        AppA["App注册: CrossTenantPeering-TenantA<br/>appId: 626679f8-..."]
        SPA["服务主体 (SP-A)"]
    end

    subgraph TenantB["租户B (yutedemo.partner.onmschina.cn)"]
        subgraph SubB["订阅 0f2ef8cd-..."]
            subgraph RGB["rg-peering-test"]
                subgraph VNetB["vnet-peering-test-b<br/>10.70.0.0/16"]
                    SubnetB1["snet-test<br/>10.70.1.0/24"]
                    VMB["vm-peering-test-b<br/>10.70.1.4"]
                end
            end
        end
        AppB["App注册: CrossTenantPeering-TenantB<br/>appId: b668f2b7-..."]
        SPB["服务主体 (SP-B)"]
    end

    VNetA <-->|"VNet Peering<br/>peer-to-tenantB ↔ peer-to-tenantA"| VNetB
    VMA <-->|"ping 成功 ~1-2ms"| VMB

    AppA --> SPA
    SPA -->|"Network Contributor"| VNetA
    SPA -->|"Network Contributor<br/>(跨租户 consent)"| VNetB

    AppB --> SPB
    SPB -->|"Network Contributor"| VNetB

    style VNetA fill:#e1f5fe
    style VNetB fill:#fff3e0
    style TenantA fill:#f3e5f5,stroke:#7b1fa2
    style TenantB fill:#e8f5e9,stroke:#388e3c
```

## 前提条件

| 条件 | 说明 |
|------|------|
| Azure 环境 | Azure China 21Vianet (AzureChinaCloud) |
| 租户A管理员 | 需要全局管理员或应用程序管理员角色（用于创建 App 注册和授予 admin consent） |
| 租户B管理员 | 需要全局管理员或应用程序管理员角色 |
| 两侧订阅权限 | 需要 VNet 所在资源组的 Network Contributor 或更高权限 |
| VNet 地址空间 | 两个 VNet 的地址空间**不能重叠** |
| 区域 | 两个 VNet 须在同一区域或支持跨区域 peering 的区域 |

## 权限要求详细说明

### 租户A 所需权限

| 操作 | 所需角色/权限 | 范围 |
|------|-------------|------|
| 创建 App 注册 | **Application Administrator** 或 **Global Administrator** | 租户级别 |
| 修改 App 为多租户 | **Application Administrator** 或 **Global Administrator** | 租户级别 |
| 管理员同意租户B的 App | **Global Administrator** | 租户级别 |
| 为 SP 分配 Network Contributor | **Owner** 或 **User Access Administrator** | VNet 资源 |
| 创建 VNet 子网 | **Network Contributor** | VNet 资源 |
| 创建 VM | **Virtual Machine Contributor** + **Network Contributor** | 资源组 |

### 租户B 所需权限

| 操作 | 所需角色/权限 | 范围 |
|------|-------------|------|
| 创建资源组 | **Contributor** | 订阅级别 |
| 创建 VNet | **Network Contributor** | 资源组 |
| 创建 VM | **Virtual Machine Contributor** + **Network Contributor** | 资源组 |
| 创建 App 注册 | **Application Administrator** 或 **Global Administrator** | 租户级别 |
| 为 SP 分配 Network Contributor | **Owner** 或 **User Access Administrator** | VNet 资源 |
| 管理员同意租户A的 App（authorize 端点） | 普通用户即可（若 App 仅请求 User.Read） | 用户级别 |

### 服务主体 (SP) 所需权限

用于创建 Peering 的 SP 需要在**两个租户的 VNet** 上拥有 **Network Contributor** 角色：

```
SP (CrossTenantPeering-TenantA / appId: 626679f8-...)
├── 租户A: VNet vnet-avd-haier → Network Contributor
└── 租户B: VNet vnet-peering-test-b → Network Contributor
```

## 操作步骤

### 第一阶段：准备基础资源

#### 1.1 在租户A创建测试子网

```bash
# 登录租户A
az login --tenant <TENANT_A_ID> --use-device-code

# 创建测试子网（地址空间不与现有子网冲突）
az network vnet subnet create \
  --resource-group rg-avd-haier-20260312 \
  --vnet-name vnet-avd-haier \
  --name snet-test \
  --address-prefix 10.60.10.0/24
```

#### 1.2 在租户A创建测试 VM

```bash
az vm create \
  --resource-group rg-avd-haier-20260312 \
  --name vm-peering-test-a \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --vnet-name vnet-avd-haier \
  --subnet snet-test \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard \
  --nsg-rule SSH \
  --no-wait
```

#### 1.3 在租户B创建资源组、VNet 和 VM

```bash
# 登录租户B
az login --tenant <TENANT_B_ID> --use-device-code

# 创建资源组
az group create --name rg-peering-test --location chinanorth3

# 创建 VNet（地址空间须与租户A的 VNet 不重叠）
az network vnet create \
  --resource-group rg-peering-test \
  --name vnet-peering-test-b \
  --address-prefix 10.70.0.0/16 \
  --subnet-name snet-test \
  --subnet-prefix 10.70.1.0/24 \
  --location chinanorth3

# 创建测试 VM
az vm create \
  --resource-group rg-peering-test \
  --name vm-peering-test-b \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --vnet-name vnet-peering-test-b \
  --subnet snet-test \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard \
  --nsg-rule SSH \
  --no-wait
```

### 第二阶段：配置跨租户认证（App 注册 + 服务主体）

> **核心原理**：跨租户 VNet Peering 需要一个服务主体同时拥有两个租户 VNet 的 Network Contributor 权限。通过多租户 App 注册 + admin consent 实现跨租户信任。

#### 2.1 在租户A创建多租户 App 注册

```bash
# 登录租户A
az login --tenant <TENANT_A_ID> --use-device-code

# 创建 App
az ad app create --display-name "CrossTenantPeering-TenantA" --query "{appId:appId}" -o json
# 记录 appId，例如: 626679f8-be47-4d38-b425-9b76bd219c16

# 设置为多租户
az ad app update --id <APP_A_ID> --sign-in-audience AzureADMultipleOrgs

# 添加 redirect URI（admin consent 需要）
az ad app update --id <APP_A_ID> --web-redirect-uris "https://www.microsoft.com/"

# 添加 Microsoft Graph User.Read 权限（consent 流程需要）
az ad app permission add --id <APP_A_ID> \
  --api 00000003-0000-0000-c000-000000000000 \
  --api-permissions e1fe6dd8-ba31-4d61-89e7-88639da4683d=Scope

# 创建密钥
az ad app credential reset --id <APP_A_ID> --query "{appId:appId, password:password}" -o json
# 记录 password

# 创建服务主体
az ad sp create --id <APP_A_ID>

# 授予 SP 对租户A VNet 的 Network Contributor 权限
az role assignment create \
  --assignee <APP_A_ID> \
  --role "Network Contributor" \
  --scope "/subscriptions/<SUB_A>/resourceGroups/<RG_A>/providers/Microsoft.Network/virtualNetworks/<VNET_A>"
```

#### 2.2 在租户B创建 App 注册（可选，仅用于 consent 流程）

```bash
# 登录租户B
az login --tenant <TENANT_B_ID> --use-device-code

# 创建 App
az ad app create --display-name "CrossTenantPeering-TenantB" --query "{appId:appId}" -o json

# 设置为多租户
az ad app update --id <APP_B_ID> --sign-in-audience AzureADMultipleOrgs

# 添加 redirect URI
az ad app update --id <APP_B_ID> --web-redirect-uris "https://www.microsoft.com/"

# 添加 Microsoft Graph User.Read 权限
az ad app permission add --id <APP_B_ID> \
  --api 00000003-0000-0000-c000-000000000000 \
  --api-permissions e1fe6dd8-ba31-4d61-89e7-88639da4683d=Scope

# 创建服务主体
az ad sp create --id <APP_B_ID>

# 授予 SP 对租户B VNet 的 Network Contributor 权限
az role assignment create \
  --assignee <APP_B_ID> \
  --role "Network Contributor" \
  --scope "/subscriptions/<SUB_B>/resourceGroups/<RG_B>/providers/Microsoft.Network/virtualNetworks/<VNET_B>"
```

#### 2.3 跨租户 Admin Consent（关键步骤）

在租户A中同意租户B的 App（用租户A管理员在浏览器打开）：
```
https://login.partner.microsoftonline.cn/<TENANT_A_ID>/adminconsent?client_id=<APP_B_ID>&redirect_uri=https://www.microsoft.com/
```

在租户B中同意租户A的 App（用租户B管理员在浏览器打开）：
```
https://login.partner.microsoftonline.cn/<TENANT_B_ID>/adminconsent?client_id=<APP_A_ID>&redirect_uri=https://www.microsoft.com/
```

> **注意**：如果用户不是全局管理员，adminconsent 会报权限不足。可改用 authorize 端点：
> ```
> https://login.partner.microsoftonline.cn/<TENANT_ID>/oauth2/authorize?client_id=<APP_ID>&response_type=code&redirect_uri=https://www.microsoft.com/
> ```

#### 2.4 在租户B给租户A的 SP 授权 VNet B

```bash
# 登录租户B
az login --tenant <TENANT_B_ID> --use-device-code

# 给租户A的 SP 在租户B的 VNet 上授予 Network Contributor
az role assignment create \
  --assignee <APP_A_ID> \
  --role "Network Contributor" \
  --scope "/subscriptions/<SUB_B>/resourceGroups/<RG_B>/providers/Microsoft.Network/virtualNetworks/<VNET_B>"
```

### 第三阶段：创建跨租户 VNet Peering

> **核心方法**：使用同一个 SP 以 client_credentials 方式获取两个租户的令牌，通过 REST API 的 `x-ms-authorization-auxiliary` 头传递辅助令牌。

#### 3.1 创建 VNet B → VNet A 的 Peering

```bash
# 以 SP 身份登录租户B
az login --service-principal \
  -u <APP_A_ID> \
  -p "<APP_A_SECRET>" \
  --tenant <TENANT_B_ID>

# 获取租户A的辅助令牌
AUX_TOKEN_A=$(curl -s -X POST \
  "https://login.partner.microsoftonline.cn/<TENANT_A_ID>/oauth2/token" \
  -d "grant_type=client_credentials&client_id=<APP_A_ID>&client_secret=<APP_A_SECRET>&resource=https://management.chinacloudapi.cn" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 创建 Peering（租户B VNet → 租户A VNet）
az rest --method put \
  --headers "x-ms-authorization-auxiliary=Bearer ${AUX_TOKEN_A}" \
  --url "https://management.chinacloudapi.cn/subscriptions/<SUB_B>/resourceGroups/<RG_B>/providers/Microsoft.Network/virtualNetworks/<VNET_B>/virtualNetworkPeerings/peer-to-tenantA?api-version=2023-05-01" \
  --body '{
    "properties": {
      "remoteVirtualNetwork": {
        "id": "/subscriptions/<SUB_A>/resourceGroups/<RG_A>/providers/Microsoft.Network/virtualNetworks/<VNET_A>"
      },
      "allowVirtualNetworkAccess": true,
      "allowForwardedTraffic": true
    }
  }'
```

#### 3.2 创建 VNet A → VNet B 的 Peering

```bash
# 以 SP 身份登录租户A
az login --service-principal \
  -u <APP_A_ID> \
  -p "<APP_A_SECRET>" \
  --tenant <TENANT_A_ID>

# 获取租户B的辅助令牌
AUX_TOKEN_B=$(curl -s -X POST \
  "https://login.partner.microsoftonline.cn/<TENANT_B_ID>/oauth2/token" \
  -d "grant_type=client_credentials&client_id=<APP_A_ID>&client_secret=<APP_A_SECRET>&resource=https://management.chinacloudapi.cn" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# 创建 Peering（租户A VNet → 租户B VNet）
az rest --method put \
  --headers "x-ms-authorization-auxiliary=Bearer ${AUX_TOKEN_B}" \
  --url "https://management.chinacloudapi.cn/subscriptions/<SUB_A>/resourceGroups/<RG_A>/providers/Microsoft.Network/virtualNetworks/<VNET_A>/virtualNetworkPeerings/peer-to-tenantB?api-version=2023-05-01" \
  --body '{
    "properties": {
      "remoteVirtualNetwork": {
        "id": "/subscriptions/<SUB_B>/resourceGroups/<RG_B>/providers/Microsoft.Network/virtualNetworks/<VNET_B>"
      },
      "allowVirtualNetworkAccess": true,
      "allowForwardedTraffic": true
    }
  }'
```

### 第四阶段：验证

#### 4.1 检查 Peering 状态

双向 Peering 创建成功后，状态应为：
- `peeringState`: **Connected**
- `peeringSyncLevel`: **FullyInSync**

#### 4.2 Ping 测试

```bash
# 从 VM B ping VM A
az vm run-command invoke \
  --resource-group rg-peering-test \
  --name vm-peering-test-b \
  --command-id RunShellScript \
  --scripts "ping -c 4 10.60.10.4"

# 从 VM A ping VM B
az vm run-command invoke \
  --resource-group rg-avd-haier-20260312 \
  --name vm-peering-test-a \
  --command-id RunShellScript \
  --scripts "ping -c 4 10.70.1.4"
```

## 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| `AADSTS700016: Application not found` | App 是单租户(AzureADMyOrg) | 修改为多租户: `az ad app update --id <ID> --sign-in-audience AzureADMultipleOrgs` |
| `AADSTS650056: Misconfigured application` | App 未配置 API 权限 | 添加 Microsoft Graph User.Read 权限 |
| `AADSTS500113: No reply address` | App 未配置 redirect URI | 添加: `az ad app update --id <ID> --web-redirect-uris "https://www.microsoft.com/"` |
| `LinkedAuthorizationFailed` | 当前身份无法访问远端订阅 | 使用 SP + 辅助令牌(x-ms-authorization-auxiliary) 方式 |
| `AuxiliaryTokensInvalidUserIdentity` | 辅助令牌的 client 与主身份不同 | 确保主登录和辅助令牌使用**同一个 SP** |
| `admin-consent` 不支持 | 21Vianet 限制 | 改用 `authorize` 端点或 CLI 方式注册 SP |
| `需要管理员批准` | 用户非全局管理员 | 使用全局管理员账号操作 adminconsent |

## Azure China 特殊注意事项

- 登录端点：`login.partner.microsoftonline.cn`（非 `login.microsoftonline.com`）
- 设备登录页：`microsoft.com/deviceloginchina`
- Management API：`management.chinacloudapi.cn`（非 `management.azure.com`）
- `az ad app permission admin-consent` 命令在 21Vianet 不支持，须通过浏览器 URL 方式
- OAuth2 token 端点：`login.partner.microsoftonline.cn/{tenantId}/oauth2/token`
- resource 参数：`https://management.chinacloudapi.cn`

## 清理资源

```bash
# 租户A：删除 peering、子网、VM、App 注册
az login --tenant <TENANT_A_ID> --use-device-code
az network vnet peering delete -g rg-avd-haier-20260312 -n peer-to-tenantB --vnet-name vnet-avd-haier
az vm delete -g rg-avd-haier-20260312 -n vm-peering-test-a --yes
az network vnet subnet delete -g rg-avd-haier-20260312 --vnet-name vnet-avd-haier -n snet-test
az ad app delete --id <APP_A_ID>

# 租户B：删除资源组和 App 注册
az login --tenant <TENANT_B_ID> --use-device-code
az group delete --name rg-peering-test --yes --no-wait
az ad app delete --id <APP_B_ID>
```
