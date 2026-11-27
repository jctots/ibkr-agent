# ibkr-agent

**[Read it on GitHub Pages →](https://jctots.github.io/ibkr-agent/)**

How an AI coding agent (Claude Code) works on a user's Interactive Brokers accounts without being able to trade on its own: what the system is for, how it's built, and the guards that make sure no live order goes out unless the user presses Transmit.

- **[System](https://jctots.github.io/ibkr-agent/)**: purpose and goals, the agent and its container, the order gate (the only API client to TWS), market-intel, the backtester, strategies, roadmap, releases.
- **[Gate rules](https://jctots.github.io/ibkr-agent/rules.html)**: every rule the order gate checks, the goal it serves, and why.
- **[Signal register](https://jctots.github.io/ibkr-agent/signal-register.html)**: every market signal the agent reads, its source and its state.

These pages are exported from a private working repository, where the agent, the gate and the strategy work live. References to private records are left out, and figures in the examples are illustrative.
