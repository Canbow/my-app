# Integration Map

How components connect and what data flows between them.

### Erc721-stylus --> Frontend-scaffold

- **Source**: Erc721-stylus (`302eda48`)
  - Output ports: NFT Contract (contract)
- **Target**: Frontend-scaffold (`b7c916db`)
  - Input ports: Contract ABI (contract), Network Config (config)

### Frontend-scaffold --> Wallet-auth

- **Source**: Frontend-scaffold (`b7c916db`)
  - Output ports: App Context (config)
- **Target**: Wallet-auth (`1715ef4d`)
  

### Frontend-scaffold --> Ipfs-storage

- **Source**: Frontend-scaffold (`b7c916db`)
  - Output ports: App Context (config)
- **Target**: Ipfs-storage (`844fa38a`)
  

### Erc721-stylus --> Smartcache-caching

- **Source**: Erc721-stylus (`302eda48`)
  - Output ports: NFT Contract (contract)
- **Target**: Smartcache-caching (`67b74939`)
  - Input ports: Contract Input (contract)

### Frontend-scaffold --> Openclaw-agent

- **Source**: Frontend-scaffold (`b7c916db`)
  - Output ports: App Context (config)
- **Target**: Openclaw-agent (`4ec95ab2`)
  - Input ports: Agent Prompt (config)
