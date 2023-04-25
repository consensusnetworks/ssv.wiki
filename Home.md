# Consensus Networks SSV Wiki

General wiki notes for SSV development

## Images

**Build and Push**

Use docker buildx to build and push new images. For example, for consensusnetworks/ssv-node:

```zsh
docker buildx build --push --platform linux/amd64,linux/arm64 -t consensusnetworks/ssv-node .
```

## Nodes

**Common Troubleshooting Operations**

- Nginx pid error
  - Message is `open() "/run/nginx.pid" failed (2: No such file or directory)`
  - Fix is:
    ```zsh
    sudo nginx -c /etc/nginx/nginx.conf
    sudo nginx -s reload
    ```

