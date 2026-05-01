👉 https://github.com/GitDigital-Solana/solana-transaction-simulator

---

🧩 Repository — solana-transaction-simulator

1. Repository Overview

Name: solana-transaction-simulator  
Purpose:  
A GitHub App that simulates Solana transactions on pull requests to detect:

- Compute unit overuse  
- Account mismatches  
- Instruction failures  
- Missing signers  
- Rent exemption issues  
- Anchor constraint violations  
- Program logs & error traces  
- Preflight simulation failures  

It comments directly on PRs with simulation results.

This is your Solana runtime preview engine.

---

2. Folder Structure

`text
solana-transaction-simulator/
  .github/
    workflows/
      ci.yml
      simulation-test.yml
  src/
    index.ts
    config.ts
    github/
      client.ts
      pr-commenter.ts
      file-service.ts
    solana/
      rpc-client.ts
      simulator.ts
      log-parser.ts
      cu-estimator.ts
    webhooks/
      router.ts
      handlers/
        pull_request.ts
        push.ts
  docs/
    architecture.md
    simulation-flow.md
    rpc-config.md
  test/
    simulator.test.ts
    log-parser.test.ts
  app.yml
  package.json
  tsconfig.json
  README.md
  .eslintrc.cjs
  .gitignore
`

---

3. README.md

`markdown

Solana Transaction Simulator

Solana Transaction Simulator is a GitHub App that simulates Solana transactions on pull requests to detect runtime issues before merging.

It acts as a preflight engine for Solana programs.

Features

- Simulates transactions using Solana RPC
- Detects compute-unit overuse
- Parses logs and error traces
- Identifies missing accounts or signers
- Validates Anchor constraints
- Comments results directly on PRs
- Supports custom simulation configs

Example PR comment

`
🧪 Solana Transaction Simulation Results

Program: my_program
Status: ❌ Failed

Error:
  AnchorError: ConstraintSeeds
  Account "vault" did not match expected PDA

Compute Units Used: 38,122
Logs:
  - Program log: "Starting transfer..."
  - Program log: "Constraint violation"
`

Configuration

Add .solana-simulator.yml:

`yaml
rpc:
  endpoint: "https://api.mainnet-beta.solana.com"
  commitment: "processed"

simulation:
  max_cu: 200000
  failonerror: true
  include_logs: true
`

Events

- pull_request
- push

Development

`bash
pnpm install
pnpm dev
`

License

MIT
`

---

4. app.yml

`yaml
name: Solana Transaction Simulator
url: https://github.com/apps/solana-transaction-simulator
hook_attributes:
  url: https://your-domain.com/webhooks/github
redirect_url: https://your-domain.com/app/callback
callback_urls:
  - https://your-domain.com/app/callback
public: false
default_permissions:
  contents: read
  metadata: read
  pull_requests: write
default_events:
  - pull_request
  - push
`

---

5. GitHub Actions: ci.yml

`yaml
name: CI

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: pnpm install
      - run: pnpm lint
      - run: pnpm test
`

---

6. GitHub Actions: simulation-test.yml

`yaml
name: Simulation Test

on:
  workflow_dispatch:

jobs:
  simulate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "Simulating Solana transaction..."
`

---

7. src/index.ts

`ts
import { createNodeMiddleware, Webhooks } from "@octokit/webhooks";
import { App } from "@octokit/app";
import { createServer } from "http";
import { router } from "./webhooks/router";

const appId = process.env.APP_ID!;
const privateKey = process.env.PRIVATE_KEY!;
const webhookSecret = process.env.WEBHOOK_SECRET!;

const app = new App({ appId, privateKey });
const webhooks = new Webhooks({ secret: webhookSecret });

router(webhooks, app);

const middleware = createNodeMiddleware(webhooks);

const port = process.env.PORT || 3005;
createServer(middleware).listen(port, () => {
  console.log(Solana Transaction Simulator running on :${port});
});
`

---

8. Webhook Router

`ts
import type { Webhooks } from "@octokit/webhooks";
import type { App } from "@octokit/app";
import { handlePullRequest } from "./handlers/pull_request";
import { handlePush } from "./handlers/push";

export function router(webhooks: Webhooks, app: App) {
  webhooks.on("pull_request", (event) => handlePullRequest(event, app));
  webhooks.on("push", (event) => handlePush(event, app));
}
`

---

9. Simulation Engine

src/solana/simulator.ts

`ts
import { RpcClient } from "./rpc-client";
import { LogParser } from "./log-parser";
import { CuEstimator } from "./cu-estimator";

export class Simulator {
  constructor(private rpc: RpcClient, private config: any) {}

  async simulate(tx: string) {
    const result = await this.rpc.simulateTransaction(tx);

    const logs = LogParser.parse(result.logs || []);
    const cu = CuEstimator.estimate(logs);

    return {
      success: !result.err,
      error: result.err,
      logs,
      computeUnits: cu
    };
  }
}
`

---

10. RPC Client

src/solana/rpc-client.ts

`ts
import fetch from "node-fetch";

export class RpcClient {
  constructor(private endpoint: string) {}

  async simulateTransaction(tx: string) {
    const body = {
      jsonrpc: "2.0",
      id: 1,
      method: "simulateTransaction",
      params: [tx, { sigVerify: false, commitment: "processed" }]
    };

    const res = await fetch(this.endpoint, {
      method: "POST",
      body: JSON.stringify(body),
      headers: { "Content-Type": "application/json" }
    });

    const json = await res.json();
    return json.result;
  }
}
`

---

11. Log Parser

src/solana/log-parser.ts

`ts
export class LogParser {
  static parse(logs: string[]) {
    return logs.map((line) => {
      if (line.includes("Program log:")) {
        return { type: "log", message: line.replace("Program log: ", "") };
      }
      if (line.includes("error")) {
        return { type: "error", message: line };
      }
      return { type: "info", message: line };
    });
  }
}
`

---

12. Compute Unit Estimator

src/solana/cu-estimator.ts

`ts
export class CuEstimator {
  static estimate(logs: any[]) {
    let cu = 0;

    for (const log of logs) {
      if (log.message.includes("consumed")) {
        const match = log.message.match(/consumed (\d+) of/);
        if (match) cu = parseInt(match[1], 10);
      }
    }

    return cu;
  }
}
`

---

