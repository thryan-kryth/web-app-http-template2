# Integration Map

How components connect and what data flows between them.

### Web2-frontend-scaffold --> Http-api

- **Source**: Web2-frontend-scaffold (`b04e9ec2`)
  - Output ports: Frontend App (config)
- **Target**: Http-api (`e606d7cd`)
  - Input ports: Request Input (config)

### Http-api --> Transform

- **Source**: Http-api (`e606d7cd`)
  - Output ports: Response (config)
- **Target**: Transform (`58b777e5`)
  - Input ports: Input (config)

### Transform --> If-else

- **Source**: Transform (`58b777e5`)
  - Output ports: Output (config)
- **Target**: If-else (`735424b3`)
  - Input ports: Input (config)

### If-else --> Email-smtp

- **Source**: If-else (`735424b3`)
  - Output ports: True Branch (config), False Branch (config)
- **Target**: Email-smtp (`c7570d17`)
  - Input ports: Trigger (config)
