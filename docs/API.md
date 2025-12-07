# API 文档

## 编排接口
### Orchestrator API
```yaml
apiVersion: orchestration.v1
kind: Workflow
metadata:
  name: example-workflow
spec:
  steps:
    - name: deploy
      action: apply
      # 参数说明不完整
```

### Cluster Management
```bash
# 添加集群
orc cluster add --name prod --kubeconfig /path/to/kubeconfig
# 缺少参数详细说明
```

## 配置
主要配置文件位于 `config/orchestration.yaml`。