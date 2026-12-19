# Azure Container Apps Sandbox 使用手册

本手册面向初次使用 ACA Sandbox 的开发者。你将了解它适合哪些工作负载，使用 `aca` CLI 创建并验证一个 Ubuntu 沙箱，并掌握文件传输、网络控制、状态恢复和资源清理等常用操作。

- [功能特征](#功能特征)
- [快速入门](#快速入门)
- [主要功能操作手册](#主要功能操作手册)
- [故障排查](#故障排查)

## 功能特征

**ACA Sandbox 是 Azure 托管的、按需启动的隔离 Linux 环境。** 每个沙箱运行在自己的轻量虚拟机（microVM）中，有独立的内核和计算、存储、网络边界。多个沙箱由同一区域内的沙箱组（Sandbox Group，Azure 资源类型 `Microsoft.App/SandboxGroups`）管理。磁盘镜像、快照、卷、密钥和托管标识都以沙箱组为管理范围。

| 功能 | 说明 |
| --- | --- |
| 硬件级隔离 | 每个任务可使用独立沙箱，适合编码 Agent、运行不受信任的代码和按用户分配开发环境。隔离不能替代网络控制和最小权限。 |
| 快速启动与按需扩展 | 从缓存镜像启动可低于一秒；可按任务并行创建沙箱，实际并发受区域、订阅和配额限制。 |
| 暂停、恢复与克隆 | 内存模式保留内存和磁盘，适合恢复进程；磁盘模式只保留磁盘。独立快照可用于创建新的沙箱。 |
| 镜像与持久化存储 | 使用公开磁盘镜像，或从 OCI 容器镜像构建专用磁盘；需要跨沙箱保留的数据放在卷中。 |
| 网络控制 | 可为沙箱内的 HTTP 服务发布 HTTPS 地址，也可通过出站策略限制访问目标。**未配置出站策略时，出站不受该策略限制。** |
| 停止计算计费 | 沙箱停止时不收取 CPU 和内存费用；磁盘、快照、卷等存储仍可能产生费用。 |

**如何选型：** 长期运行网站或 API，优先使用普通 ACA App；执行完即退出的批处理用 ACA Job；由会话池托管的短时脚本执行可用 Dynamic Sessions。需要独立环境、主动暂停和恢复、保留多轮任务状态时，选 ACA Sandbox。例如：为每个 PR 创建沙箱跑测试，等待评审时暂停，收到反馈后从原环境继续。

## 快速入门

需要 Azure 订阅、已安装的 [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)、`jq`，以及在目标资源组创建沙箱组的权限。下面的资源操作示例使用 Bash；Windows 用户可在 WSL 或 Git Bash 中运行 Bash 示例。命令会创建实际 Azure 资源，请使用测试订阅，并在练习结束后清理。

### 安装 CLI 并登录

Linux / macOS：

```bash
curl -fsSL https://aka.ms/aca-cli-install | sh

aca --version
az account show -o none 2>/dev/null || az login
aca auth status >/dev/null 2>&1 || aca auth login
az account show --query '{subscription:name,id:id,tenant:tenantId}' -o table
```

Windows PowerShell：

```powershell
irm https://aka.ms/aca-cli-install-ps | iex

aca --version
az account show -o none 2>$null
if ($LASTEXITCODE -ne 0) { az login }
aca auth status *> $null
if ($LASTEXITCODE -ne 0) { aca auth login }
```

在沙箱或容器中给 Agent 自行安装 CLI，也使用同样的安装方式。`az` 用于 Azure 登录和资源组操作；沙箱管理使用 `aca sandboxgroup` 和 `aca sandbox`，不是 `az containerapp`。

### 创建沙箱组并检查权限

确认当前订阅是目标订阅。将示例名称换成你专用的测试资源组和沙箱组名称，并选择订阅支持的区域。如果复用现有资源组，跳过 `az group create`。

```bash
RESOURCE_GROUP='aca-sandbox-lab-rg'
SANDBOX_GROUP='aca-sandbox-lab'
LOCATION='westus2'
SUBSCRIPTION_ID=$(az account show --query id -o tsv)

az group create --name "$RESOURCE_GROUP" --location "$LOCATION" \
  --subscription "$SUBSCRIPTION_ID"

aca sandboxgroup create --name "$SANDBOX_GROUP" --location "$LOCATION" \
  --resource-group "$RESOURCE_GROUP" --subscription "$SUBSCRIPTION_ID" \
  --set-config

aca doctor
```

`--set-config` 保存默认订阅、资源组、沙箱组和区域。创建组时 CLI 会尝试为调用者分配 `Container Apps SandboxGroup Data Owner`。如果 `aca doctor` 显示缺少该角色，请由有角色分配权限的管理员修复；给其他用户授权时也可使用下列命令。`PRINCIPAL_ID` 填写目标用户的 Entra **对象 ID**；如果目标就是当前登录用户，可用 `az ad signed-in-user show --query id -o tsv` 查询。

```bash
aca sandboxgroup role create \
  --role "Container Apps SandboxGroup Data Owner" \
  --principal-id "${PRINCIPAL_ID:?请先设置目标用户的对象 ID}"
aca doctor
```

诊断通过后，再创建沙箱。

### 创建 Ubuntu 沙箱并验证

```bash
LAB_LABEL="aca-lab-$(date +%s)-$$"
aca sandbox create --disk ubuntu --label "name=$LAB_LABEL"

SANDBOX_ID=$(aca sandbox list -l "name=$LAB_LABEL" -o json |
  jq -er 'if length == 1 then .[0].id else error("Expected exactly one sandbox") end')

aca sandbox exec --id "${SANDBOX_ID:?未获取到沙箱 ID}" \
  -c 'echo "Hello from ACA Sandbox"; uname -s'
```

预期看到 `Hello from ACA Sandbox` 和 `Linux`。后续示例沿用当前终端中的 `SANDBOX_ID`。想继续练习就保留这个沙箱；只做快速入门则直接跳到[清理资源](#清理资源)。

## 主要功能操作手册

### 查找沙箱、执行命令与打开终端

```bash
aca sandbox list
aca sandbox get --id "$SANDBOX_ID"
aca sandbox exec --id "$SANDBOX_ID" -c 'pwd && ls -la'
aca sandbox shell --id "$SANDBOX_ID"
```

`exec` 执行一次命令并返回输出；`shell` 打开交互式终端，用 `exit` 退出。用 `--id` 精确定位单个实例，或用 `aca sandbox list -l 'role=worker'` 按标签筛选。不要用 SSH、SCP 或 rsync 连接沙箱。

创建时可用 `--cpu 2000m --memory 4096Mi` 指定 2 vCPU 和 4 GiB 内存，用多个 `--label key=value` 标记用途，用 `--env 'APP_MODE=dev'` 传入非敏感配置。

### 上传和下载文件

以本地的 `input.txt` 为例；请先准备该文件。下载示例会写入当前目录，请选择未占用的文件名。

```bash
aca sandbox fs write --id "$SANDBOX_ID" --file ./input.txt --path /tmp/input.txt
aca sandbox fs ls --id "$SANDBOX_ID" --path /tmp
aca sandbox fs cat --id "$SANDBOX_ID" --path /tmp/input.txt > ./downloaded-input.txt
```

可用 `fs stat` 查看文件元数据，或用 `fs mkdir` 创建目录。脚本应检查下载命令的退出码：失败时本地重定向仍可能创建空文件。

### 暂停、恢复和设置自动暂停

```bash
aca sandbox lifecycle set --id "$SANDBOX_ID" \
  --auto-suspend enable --mode Memory --idle-timeout-seconds 60
aca sandbox stop --id "$SANDBOX_ID"
aca sandbox get --id "$SANDBOX_ID"
aca sandbox resume --id "$SANDBOX_ID"
```

`Memory` 模式保留内存和磁盘；只需要文件状态时可选择磁盘模式。自动暂停按服务判定的空闲时间触发；持续打开交互终端或持续收到入站请求都可能让沙箱保持活跃。若版本不识别上述参数，请先看 `aca sandbox lifecycle set --help` 和[生命周期文档](https://sandboxes.azure.com/docs/sandboxes/sandbox/lifecycle)，不要把停止和删除混用。

### 创建快照并恢复到新沙箱

在源沙箱处于运行状态时创建快照。使用本次练习独有的快照名称。

```bash
SNAPSHOT_NAME="$LAB_LABEL-snap"
aca sandbox snapshot --id "$SANDBOX_ID" --name "$SNAPSHOT_NAME"
aca sandboxgroup snapshot list
aca sandbox create --snapshot "$SNAPSHOT_NAME" --label "name=$LAB_LABEL-restored"
```

恢复会创建**新沙箱**，不会覆盖源实例。快照不包含出站策略、入站端口或 VNet 配置；恢复后先为新实例重新配置所需网络策略，再交给工作负载。快照可能含有文件和内存中的敏感数据，分享或长期保留前应检查。删除沙箱之前，优先导出重要数据，或创建快照并确认可恢复。

### 选择镜像并挂载持久卷

```bash
aca sandboxgroup disk list-public
aca sandboxgroup disk list

VOLUME_NAME="$LAB_LABEL-data"
aca sandboxgroup volume create --name "$VOLUME_NAME" --type AzureBlob
aca sandbox mount --id "$SANDBOX_ID" --volume "$VOLUME_NAME" --path /mnt/shared
aca sandboxgroup volume list
```

公开镜像用 `--disk` 指定名称；专用镜像用 `--disk-id` 指定 ID。可用 `aca sandboxgroup disk create --image docker.io/library/alpine:3.19 --name lab-alpine` 从 OCI 镜像构建磁盘，待镜像就绪后再使用。也可用 `aca sandbox commit --id "$SANDBOX_ID" --name lab-base` 将当前根文件系统制成磁盘镜像；它与快照不同，不保留运行进程的内存。

卷属于沙箱组，不随单个沙箱删除。`AzureBlob` 支持多个实例挂载，适合共享读多写少的数据，不适合并发写入；`DataDisk` 同时只允许一个沙箱挂载，适合缓存或需要完整 POSIX 文件系统行为的工作负载。

### 发布 HTTP 服务

先在沙箱里启动 HTTP 服务，监听 `0.0.0.0:8080`，不要只绑定 `127.0.0.1`。如果镜像包含 Python 3，可在沙箱的交互式终端运行下面的例子。它只提供一个新建的演示目录，不会发布工作目录。

```bash
PREVIEW_DIR=$(mktemp -d)
printf '%s\n' 'Hello from ACA Sandbox' > "$PREVIEW_DIR/index.html"
python3 -m http.server 8080 --bind 0.0.0.0 --directory "$PREVIEW_DIR"
```

保持该终端运行，从另一个本地终端或门户发布端口。团队预览优先使用 Entra ID：在 [Sandboxes 门户](https://sandboxes.azure.com/sandbox-groups)打开目标沙箱，选择 **Add Ingress Port**，填入端口、租户 ID 和允许的用户对象 ID，再验证获授权的用户可以访问。留空允许列表可能授予整个租户访问权限，参见 [Entra 入站认证](https://sandboxes.azure.com/docs/sandboxes/sandbox/ingress-auth)。

下面是**另一种方式**，只用于无敏感内容的临时演示：匿名 HTTPS 地址可被任何拿到链接的人访问。不要对同一端口重复添加匿名路由和 Entra 路由。在新终端执行前，先从 `aca sandbox list` 找到同一沙箱并设置 `SANDBOX_ID`。

```bash
URL=$(aca sandbox port add --id "$SANDBOX_ID" --port 8080 --anonymous -o json |
  jq -er 'if type == "array" then .[0].url else .url end')
curl --fail --show-error --max-time 15 "${URL:?未获取到预览 URL}"
aca sandbox port remove --id "$SANDBOX_ID" --port 8080
```

确认预览结束后已移除端口，再回到沙箱终端按 `Ctrl+C` 停止演示服务。

### 限制出站流量与管理凭据

在运行第三方代码或 Agent 任务之前设置出站策略：默认拒绝，只放行经过批准的主机。以下示例只允许 `github.com`；实际克隆、下载依赖或调用模型可能涉及其他主机，应逐项核实，而不是放开全部访问。

```bash
aca sandbox egress set --id "$SANDBOX_ID" \
  --default Deny --rule 'github.com:Allow' --traffic-inspection Full
aca sandbox egress show --id "$SANDBOX_ID"
```

从沙箱内分别测试获准和未获准的目的地主机，确认结果符合策略。若要在创建时就启用控制，可在 `aca sandbox create` 中使用 `--egress-default Deny` 和 `--egress-rule 'github.com:Allow'`，或通过 YAML 配置。

访问 Azure 服务时，优先考虑组级[托管标识](https://sandboxes.azure.com/docs/sandboxes/identity)和最小范围的 Azure RBAC。组内沙箱可使用该标识，因此不同信任级别的任务宜分组。外部服务需要 API 密钥时，可在门户的 **Secrets** 中管理组级密钥，并在受支持的[出站请求头转换](https://sandboxes.azure.com/docs/sandboxes/sandbox/egress)中引用；不要把真实密钥写入 YAML、镜像、Git 或日志。

### 用 YAML 创建可复现的沙箱

命令式 `create` 适合临时试验；推荐用 YAML 管理需要评审、复现或纳入 CI/CD 的配置。在没有 `sandbox.yaml` 的目录中生成模板；已有同名文件时直接编辑，不要覆盖。

```bash
aca sandbox init > sandbox.yaml
```

按需编辑 `disk`、`resources`、`lifecycle.autoSuspendPolicy`、`egressPolicy`，以及端口、环境变量和标签。可运行 `aca sandbox schema` 获取 JSON Schema，用于编辑器自动补全。初次调试可只做 `validate`；`apply` 会创建实际资源。

```bash
aca sandbox validate --file sandbox.yaml &&
  aca sandbox apply --file sandbox.yaml
```

### 清理资源

删除前先核对订阅、沙箱组和实例 ID，导出需要的文件或创建快照。`--yes` 跳过确认，只对明确核对过的测试实例使用。

```bash
aca sandbox get --id "${SANDBOX_ID:?请先确认待删除的沙箱 ID}" &&
  aca sandbox delete --id "$SANDBOX_ID" --yes
aca sandbox list
```

如果创建了恢复实例、YAML 实例、快照、专用镜像或卷，请单独检查并删除不再使用的资源。可以在门户查看这些资源及其依赖；删除卷会永久移除数据，须先解除所有挂载。只有当沙箱组是本次练习专用、组内没有需保留的资源时，才考虑删除整个组；不要删除共享资源组。

## 故障排查

| 现象 | 处理 |
| --- | --- |
| `aca` 找不到或不识别参数 | 检查 `PATH`、`aca --version` 和对应子命令的 `--help`。不同 CLI 版本的参数可能有变化。 |
| `aca doctor` 报告订阅、区域或组不匹配 | 对照 `az account show`、`aca config show` 和命令行参数，确认所选目标及区域支持情况。 |
| 沙箱组存在，但创建或执行返回 `403` | 确认当前身份在正确作用域拥有 `Container Apps SandboxGroup Data Owner`，等待角色传播后再运行 `aca doctor`。 |
| 预览 URL 无法访问 | 先用 `exec` 确认应用进程和端口正常，服务绑定 `0.0.0.0`；再检查发布端口、沙箱状态和 Entra 访问权限。 |
| 安装依赖或调用外部服务失败 | 检查沙箱出站策略、目的地主机及重定向目标。仅增加业务所需的规则。 |

参考资料：[Microsoft Learn 产品概览](https://learn.microsoft.com/azure/container-apps/sandboxes-overview) · [官方 CLI 快速入门](https://sandboxes.azure.com/docs/sandboxes/quickstart/setup-cli) · [配额和限制](https://sandboxes.azure.com/docs/sandboxes/limits)

本文由 GitHub Copilot 辅助编写，操作以当前版本的官方文档和 CLI 帮助为准。