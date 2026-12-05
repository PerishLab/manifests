# Manifests

开工时以及交付或关闭 Issue 前，重读组织级交付治理。Issue、拉取请求、验收与分发以该文件为准。见 [PerishLab 交付治理](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。

## Question

集群应部署哪些平台资源和产品实例，怎样凭借声明、正式分发身份和集群专属保管材料，安全验证、采用与恢复？

## Responsibility

Manifests 管理 `clusters/<cluster>/` 下的 Kubernetes 声明、集群元数据、非机密实例值和运维约束。平台包括入口与证书、共享数据服务、调度优先级、Forgejo 和封印平面。产品以正式 chart、不可变发布身份和实例值接入。

新集群以用途单词命名，如 `production`、`workshop`。新目录和文件主名用单词，历史路径经单独审查才迁移。`cluster.toml` 记录用途、Runseal profile、宿主权威仓库和稳定的 Hardrig 主机身份；资源从清单构建。所有集群 API 和 Helm 操作，包括服务端验证与恢复，均通过对应的 Runseal profile。

## Invariants

### 封印与保管

- `local://` 指向 Git 忽略的 `.local`，目录权限 0700、文件 0600。`.local/secrets/` 保管封印明文和集群专属私钥备份。只提交公证与密文，`kubeseal` 默认 `strict`，绑定 Secret 的 `name` 和 `namespace`。跨集群须用目标公证重封，受权传递现有凭据时明文只过管道，禁止打印或落入 Git。
- `perish.top` 与 `lab.perish.top` 从 `bitnami` 以 K3s `HelmChart` 安装 `kube-system/sealed-secrets-controller`，实验集群 chart 钉 `2.18.6`。公证在各自的 `secrets/pub-cert.pem`，`liberte.top` 的在 `middlewares/sealed-secrets/resources/pub-cert.pem`。离线封印用 `kubeseal --cert`，公证回读经对应 profile 用 `kubeseal --fetch-cert`，控制器名与 namespace 以该集群声明为准。`perish.top` 和 `liberte.top` 的密文随组件，实验域 DNSPod 密文留在控制器目录。
- 安装即备份，30 天轮转后更新备份。通过对应 profile 用 `kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml` 备份所有封印密钥至 `.local/secrets/` 下的 `perish-top-sealed-secrets-keys.yaml`、`lab-perish-top-sealed-secrets-keys.yaml` 或 `liberte-top-sealed-secrets-keys.yaml`。恢复先应用本集群备份再重启控制器，验证可解封。普通清单重建沿用原密钥，删除 SealedSecret 会级联回收其 Secret。重建 K3s 时优先恢复密钥；原钥无备份时旧密文无法解密，须取得新公证并重封。
- 2026-09-07 的备份各含一把与入库公证一致的密钥，`perish.top` 指纹 `A0:A9:0F:9E:FD:17:82:86`、`lab.perish.top` 为 `99:BE:F5:11:21:BE:E0:5D`、`liberte.top` 为 `2D:6B:6E:06:D6:D5:A9:94`。对应公证分别有效至 2036-06-29、2036-07-18、2036-06-29。该记录只覆盖当日，恢复前核对实际轮转与密钥覆盖。

### 旧域入口与实验命名空间

- `perish.top` 与 `lab.perish.top` 用 cert-manager `v1.20.2`（`crds.enabled`）、imroc webhook（`groupName: acme.dnspod.com`、`solverName: dnspod`）走 Let's Encrypt DNS-01。实验域钉 webhook `1.5.2` 的 release tarball，绕开会卡住的 `helm repo add`。`cert-manager/dnspod-secret` 的 `secretId`、`secretKey` 来自同一受控 DNSPod 账号，分别封印至 `clusters/perish.top/ingress/secrets/dnspod-sealedsecret.yaml` 与 `clusters/lab.perish.top/secrets/dnspod-sealedsecret.yaml`。
- 冷启动依次等待 sealed-secrets、cert-manager、webhook 就绪，应用 DNSPod 密文，确认 ClusterIssuer Ready，再等待 `kube-system` 通配证书 Ready 并接入 Traefik 默认 TLSStore。先以 `letsencrypt-staging` 验证，再用 `letsencrypt-prod`。通配只覆盖一级子域，两集群各签一套；证书申请排除对应 apex，避免共用 TXT 的 challenge 竞争。禁止旧集群恢复同名签发。实验域与旧生产域共享注册域签发配额，反复装卸 ingress 时保留 Certificate 和证书 Secret（实验域为 `wildcard-lab-perish-top-tls`），避免消耗重复签发及注册域配额。
- `perish.top` IngressRoute 用 `tls: {}`，实验 chart 可用 `traefik.ingress.kubernetes.io/router.tls: "true"`，证书由集群提供，chart 无需感知证书名。`perish.top` Traefik 保留 `kubernetesCRD.allowCrossNamespace`、`websecure.readTimeout=0s` 与回收停滞连接的 `idleTimeout`，避免慢镜像上传被截断；修改 `traefik-config.yaml` 会因 `failurePolicy: reinstall` 短暂中断入口。
- `lab.perish.top` 的 `experiments` 专供临时 Helm 实验，标签为 `estate.perish.top/cluster: lab-perish-top` 与 `estate.perish.top/purpose: helm-experiments`，禁止常驻负载。冒烟无参数、整体限 300 秒，持 `lab-perish-top.helm-smoke` 锁防自并发；安装 `infra-helm-smoke` 用 `--wait --timeout 2m`，读取同名 ConfigMap 的 `.data.result` 须恰为 `ok`。成功或失败均卸载 release、确认 ConfigMap 消失并删除临时 chart，禁止重启宿主。

### 旧域数据与中间件

- `perish.top` 与 `liberte.top` 的 PostgreSQL 独立，均为 `postgres:17-alpine`、`data` 内无头服务 `postgres.data.svc.cluster.local:5432`、20Gi PVC 落在 `/mnt/k3s`。每租户独立 database 和 LOGIN role；initdb 仅空卷首启执行，存量新增租户应显式 `CREATE ROLE`、`CREATE DATABASE`，同步 initdb 与封印，便于重建。
- `perish.top` 的 PostgreSQL 用 `perish-platform-high` 在无 swap 下优先于 runner。租户 `authentik` 与 `forgejo` 分用 `AUTHENTIK_DB_PASSWORD`、`FORGEJO_DB_PASSWORD`，同值按各自 namespace 重封。共享 Redis 只在集群内提供 `redis.data.svc:6379`，2Gi PVC、appendonly、无认证、无 eviction；authentik 用 DB 0 作 cache/broker，后续应用分配其他 DB index。`liberte.top` 只有 authentik 租户，`POSTGRES_SUPERUSER_PASSWORD`、`AUTHENTIK_DB_PASSWORD` 的明文由 `.local/secrets/liberte-top-data.env` 保管；其 Redis 在应用 namespace 内可重建，出现第二个消费者时才评估共享。
- `perish.top` MinIO 为 standalone，20Gi PVC。镜像固定 `quay.io/minio/minio:RELEASE.2025-04-22T22-12-26Z`，变更版本须验证内建 OSS console 仍返回 `loginStrategy=redirect` 并提供 authentik 登录。`s3.perish.top` 路由至 `minio.data.svc:9000`，`config.perish.top/<path>` 映射至其 `/vpn-config/<path>` 公开只读路径，`oss.perish.top` 强制 HTTPS 并路由至 `:9001`。OIDC application slug 为 `oss`，discovery 在 `https://auth.perish.top/application/o/oss/.well-known/openid-configuration`，固定回调 `https://oss.perish.top/oauth_callback`，scopes 为 `openid,profile,email,minio`，客户端凭据经 `minio-secret` 封印。
- MinIO 读取 `policy` claim，`minio:readonly`、`minio:readwrite` 分别映射 `perish-minio-readonly`、`perish-minio-readwrite`，`minio:admin`、`SuperAdmin` 映射 `consoleAdmin`。`minio-policies.yaml` 由临时官方 `mc` Pod 挂载并显式应用，root 凭据引用现有 Secret 并保持静默。初始化跳过已有策略；替换前核对旧会话依赖。
- 专用 `vpn-config-publisher` 仅可对 `vpn-config/clash/{caigou,perish}.yml` 执行 `s3:PutObject`，无 list/delete/bucket admin 权限，发布前后走公开只读链路核验。凭据仅进 secrets 仓库的 `.local/secrets/vpn-config/publish.env` 和 GitHub environment `vpn-config-production` 的 `VPN_PUBLISH_ENV_B64`。创建或重置需单独授权，从临时 `mc` Pod 的 stdin 输入，禁止常驻 Secret、Pod spec、命令行或日志携带值。

### Forgejo

- `forge` namespace 的 `git.perish.top` 使用 `code.forgejo.org/forgejo-helm/forgejo` `17.1.1`、共享 PostgreSQL 的 `forgejo` 租户、内建 leveldb 队列和内存 cache。HTTP 经 IngressRoute，rootless SSH 监听容器 `2222`，`forgejo-ssh-public` 由 K3s ServiceLB 提供公开 `:22`，宿主管理 SSH 由 Hardrig 声明。LFS/attachments 暂用 20Gi PVC，MinIO 接线待办。
- 人类登录经 authentik OAuth2 source ID 1，canonical callback 为 `https://git.perish.top/user/oauth2/authentik/callback`。`DISABLE_REGISTRATION=false` 允许外部自动建号，配合 `ALLOW_ONLY_EXTERNAL_REGISTRATION=true`、`SHOW_REGISTRATION_BUTTON=false`、`REQUIRE_EXTERNAL_REGISTRATION_PASSWORD=false`、`ENABLE_INTERNAL_SIGNIN=false`、`ENABLE_BASIC_AUTHENTICATION=false` 和 `[oauth2_client] ENABLE_AUTO_REGISTRATION=true`。
- `RequiredClaimName=forgejo_access`、`RequiredClaimValue=allowed` 控制准入；`GroupClaimName=forgejo_groups`、`AdminGroup=admin`、`RestrictedGroup=restricted` 控制角色。授权在 authentik 侧显式加入 `forgejo:user`、`forgejo:admin` 或 `forgejo:restricted`，`SuperAdmin` 也映射 Forgejo admin。缺 claim 可能显示 `Account is suspended`，应查身份源。保留 `perishadmin` 作 DB/CLI 应急，密码由 `.local/secrets/forgejo.env` 的 `FORGEJO_ADMIN_PASSWORD` 保管；Git HTTPS 用 token/OAuth 派生凭据。
- 仓库写操作走 Forgejo API，只生成用途受限的短期 admin token，成功或失败均按精确 token name 撤销，禁止持久保存。`runseal :perish @forgejo` 提供 `repo show|create|edit|delete` 等单仓库操作；按 owner 批量扫描无继任命令，重做须区分 user/org、完整分页，只修改目标非公开仓库并全量回读。
- `[actions] DEFAULT_ACTIONS_URL=self` 使短格式 `uses: owner/repo@vN` 解析到本实例。显式 URL 直连指定站点；新增短格式前先建 pull mirror。已有镜像 `actions/checkout`、`actions/download-artifact`、`actions/upload-artifact`、`denoland/setup-deno`、`dtolnay/rust-toolchain` 每 8 小时从 GitHub 同步。privileged DinD 只服务可信内部仓库，开放注册或外部合入前须重做隔离。
- 两台 mirror CI appliance 同用 `docker` label，各用本地镜像站。重建 Forgejo DB 会使其注册失效；注册 token 在 Forgejo 生成，注册及 `runner-reg` Secret 在各 mirror 集群执行和保管。

### Production

- `runseal :kube.production` 是集群入口。Ensign 正式 chart 为 `oci://ghcr.io/perishlab/charts/ensign` `0.11.0`；以 `clusters/production/cluster.toml` 的 OCI digest 为准，并验证 stable channel seal、完整分发及 chart/镜像同一发布标记。禁止用 checkout chart 或浮动镜像替代。
- 先建 `ensign` namespace 和私有 `registry` Secret（`kubernetes.io/dockerconfigjson`）。凭据沿受权的 `packages.read` 私有保管，实际 GitHub scopes 更广；缩权须显式轮换。安装或升级前应用 `ensign/access.yaml`，核对两个具 Helm 接管元数据的 ServiceAccount 及新 Pod 的 pull references。RBAC 归 chart；serve 只取指定签名 Secret，禁止获得 sudo 或 Secret 创建/更新权。
- K3s Helm 控制器独占声明式变更，禁止并行手动 Helm 写入。遵循单进程/`Recreate` 生命周期，失败须中止且保留服务现场，依据 release revision、Job 和对象状态决定下一步。入口整站转发 API 及内建浏览器资产，canonical issuer 为 `https://ensign.perish.cn/api`，客户端和 Alibaba 信任使用完整 issuer；discovery/JWKS 在 `/api/.well-known/` 下，健康在 `/api/health`。
- Production 自建独立 estate，按 Ensign bootstrap 生成 DB、sudo 和签名材料，禁止复制 Workshop 身份、会话或消费者密钥。首次人类登记和管理员创建走产品 sudo 仪式，sudo 私有恢复保管，禁止作为应用角色或授予 serve；人类密码及恢复码另行私有保管。
- Traefik 单副本，local-path PVC 保存 `/data/acme.json`，沿用既有 ACME 联系方式；443 使用 TLS-ALPN-01，HTTP 重定向 HTTPS。Ensign PostgreSQL 为 8Gi local-path PVC，核对实际 PV 与 Hardrig 数据挂载。两者为单节点存储。

### Workshop

- 根 `kustomization.yaml` 组合平台与 namespace。`dev` 父入口统一泳道 HTTPS，子 IngressRoute 匹配完整 Host，预览无 selector Service 通过现场动态 EndpointSlice 接线。Ensign、Folio 的 `values.yaml` 由各自 chart 独立读取。迁入现有资源前核对 owner、原生任务、控制器和实际操作者权限，只应用本次负责的入口。
- Traefik 保留 `RequireDualStack`，默认 TLSStore 用 `kube-system/workshop-wildcard-tls`。校验 `clusters/workshop/platform/traefik/config.yaml` 后发布到 K3s AddOn 的 `/var/lib/rancher/k3s/server/manifests/traefik-config.yaml`，核对 Helm Job、rollout、TLSStore。同步失败时保留有效 Secret，只查询 metadata、公有指纹和有效期。
- Ensign 为 `workshop-ensign` namespace、`ensign` release，issuer 为 `https://ensign.workshop.liberte.host/api`。PostgreSQL 随 release；chart 将 `<release>-web-client` ConfigMap 挂到 `ensign-web` 提供 `/client.json`。配置包括 `web.client` 与 `locus` 转发；`ensign-locus-key`、签名、sudo、DB 凭据由实例私有保管。恢复材料在 Ensign 受限的 `.local/workshop/recovery/`，生产与 pilot 的 DB 和签名独立。
- Folio 为 `dev` namespace、`folio` release，主机 `folio.workshop.liberte.host` 信任 Workshop issuer。保留 `storage.existingClaim: folio-data-v2`，chart 将 `<release>-web-client` ConfigMap 挂到 `folio-web` 提供 `/client.json`；Locus 中继缓冲存 PVC 的 `/data/locus-relay`。升级保留集群内 `jwks` 或注入可信快照，核验 `FOLIO_LOCUS_KEY` 和 `fsGroupChangePolicy: OnRootMismatch` 下的重启连续性。
- 独立 Locus 指标试点以单副本 Helm 部署写 `workshop-locus-metrics` PVC，仅经 Kubernetes API 的本机环回 port-forward 供采集器访问；探测现有 Workshop Locus HTTPS 健康入口，现网日志采集沿各自部署运行。`setup.py` 使用调用者的 0700 状态目录，核对 Wharf stable、正式镜像/chart、真实 Ensign issuer 和机器主体，取该 issuer 公钥，仅给两个来源授予 append、scan。凭证和读回留在该目录，复盘仅导入脱敏资料。
- `sample.sh` 沿用状态目录，每 15 秒采 `metrics.k8s.io` PodMetrics 和 HTTPS 健康探测，持续 24 小时。CPU 用 Kubernetes 记录时间、单位为核，探测用客户端时间、全请求耗时以秒计。按同时在场的容器最多取 32 条序列，重复序列与来源时间使用同一证据身份。失败写脱敏 NDJSON，指标窗留缺样，零 CPU 或零增量保留为有效观测。

## Non-goals

机器地址、SSH 细节、kubeconfig、私有运行状态、明文凭据与渲染后的 Secret 均不得入库。产品源码、可复用 chart、bootstrap/升级/回退实现归产品。禁止迁入已退役的 Infra Deno 运维脚本，或在本仓另建产品生命周期、Guard 或黑盒验收流水线。内容仓变更无二进制发布义务。

## Authorities

- Fleet 与 Workshop 分别持有机器声明，Hardrig 提供主机访问和 K3s 基座运维，Runseal 约束集群访问与本地保管。Workshop 接线及证书同步分别见 [本机入口](https://github.com/PerishLab/workshop/blob/main/instances/personal/README.md) 和 [设备文档](https://github.com/PerishLab/workshop/blob/main/devices/personal/README.md)。
- 产品声明和 Wharf 分发决定 chart/镜像身份，运行生命周期依产品权威。见 [Ensign 发布声明](https://github.com/PerishLab/ensign/blob/main/plumb.toml)、[Ensign chart](https://github.com/PerishLab/ensign/blob/main/charts/ensign/README.md) 与 [Folio 发布声明](https://github.com/PerishLab/folio/blob/main/plumb.toml)。
- 当前源码以 GitHub 为准，Forgejo 仍服务 cargo index 等消费者，authentik 掌管 Forgejo 和 MinIO 的身份授权。旧域身份平面、集群访问和 `mirror.perish.lan` 的迁入另办，runner 注册流程仍在冻结的 Infra `main`（`2d098f3`）的 mirror 树；原 actions 属主与 job image 仓库已归档。见 [Manifests #2](https://github.com/PerishLab/manifests/issues/2)。
- Plumb/Ectropy 经 Wharf 管理源码 Guard，Seatrial 持有可复用黑盒鉴定。宣告通过须有实际执行证据。

## Verification

- 旧域核对 `wildcard-perish-top`、`wildcard-lab-perish-top` 的 `Ready=True`，按对应 SNI 读回公有证书链。Forgejo 核对 `/api/healthz`、本地 action ref 和 mirror runner 状态；OIDC 分别验证缺 claim 拒绝、普通角色、管理员映射。
- Production 经 `runseal :kube.production` 在声明路径执行 `kubectl apply --dry-run=server -k clusters/production` 和 `kubectl diff -k clusters/production`，采用后观察 Helm release、Job、Pod、PVC、Ingress 与权限。回读健康、canonical issuer、准确的公有 JWKS，私下核对 sudo/签名字节。
- Workshop 经 `runseal :kube.workshop` 构建根及 `namespaces/dev`，核对 `kubectl auth can-i patch endpointslices -n dev`，用有权账户执行服务端 dry-run。外部通过独立 IPv6 客户端按公共 AAAA、WAN 入站、证书链/SAN、IngressRoute、Service、EndpointSlice、HTTP/API 顺序诊断。操作前读取 `helm history ensign -n workshop-ensign`、`helm history folio -n dev` 及在途 Job，记录所用 chart/镜像。Ensign 恢复后逐项验健康、API、CLI、浏览器登录/登出、OIDC 和实际权限拒绝。容器日志会轮转，长期证据走授权存储，任务只记脱敏状态、时间与关联标识。
- Locus 用 `review.py` 经环回重复读一小时探测指标窗，汇总 CPU 与探测样本质量，首小时以前的结果用于连通性。验收读回两来源，独立计数序列与样本，测一小时读端到端 p95，记录 PVC 实占、失败间隔及恢复副本的原始样本和来源授权。现场参照 1 秒 p95、30 秒缺样阈值；两用户浏览器用正式 Web 包、同源 `/api` 与 `/auth`、Ensign OIDC 客户端及各自来源授权。见 [Workshop #86](https://github.com/PerishLab/workshop/issues/86) 和 [Workshop #82](https://github.com/PerishLab/workshop/issues/82)。

## Exit

- 旧域 PostgreSQL 逻辑备份用 `pg_dumpall -U postgres` 存私有位置，恢复合并考虑应用 PVC。Forgejo 须配对恢复 DB、仓库与 PVC，封印密钥只能恢复 Secret；仓库内容缺失从备份或镜像重推。
- Production 私下离机保存配套 PostgreSQL 逻辑转储、`ensign-store`、`ensign-sudo`、`ensign-signing`、消费者密钥、ACME 状态与确切部署身份。通过对应 profile 备份，Secret 和 Helm 渲染结果均静默保管。恢复 namespace 先备齐 registry 凭据、ServiceAccount/RBAC 与配套材料，独立空 PostgreSQL 先恢复转储，再做产品有界 bootstrap replay 与启动 serve。演练仅按 UID 删除演练 namespace 并确认 PVC/PV 清理，排除生产与 Workshop。重启存活只证明本地持久化；回报 rollout、重启、备份恢复及权限结果，仅公开身份、digest、计数、就绪状态和结果。
- Workshop 先由独立宿主维护入口恢复 K3s，datastore 与 server token 配对。按 Git 修订恢复控制器和叶子入口，核对 Node Ready、双栈 Pod/Service、DNS、控制路径、资源管理者和工作负载，再验共享入口与应用。Ensign 恢复先验 PostgreSQL、签名和 issuer 连续性，按产品生命周期恢复服务，离机演练单独验收。见 [Workshop #6](https://github.com/PerishLab/workshop/issues/6)。
