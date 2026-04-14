# Architecture

## Dependency Graph

```mermaid
graph TD
  302eda48["Erc721-stylus (erc721-stylus)"]
  b7c916db["Frontend-scaffold (frontend-scaffold)"]
  67b74939["Smartcache-caching (smartcache-caching)"]
  1715ef4d["Wallet-auth (wallet-auth)"]
  844fa38a["Ipfs-storage (ipfs-storage)"]
  4ec95ab2["Openclaw-agent (openclaw-agent)"]
  302eda48 --> b7c916db
  b7c916db --> 1715ef4d
  b7c916db --> 844fa38a
  302eda48 --> 67b74939
  b7c916db --> 4ec95ab2
```

## Execution / Implementation Order

1. **Erc721-stylus** (`302eda48`)
2. **Frontend-scaffold** (`b7c916db`)
3. **Smartcache-caching** (`67b74939`)
4. **Wallet-auth** (`1715ef4d`)
5. **Ipfs-storage** (`844fa38a`)
6. **Openclaw-agent** (`4ec95ab2`)
