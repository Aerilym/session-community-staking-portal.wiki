Many features built for this fork are also applicable to the official upstream repo, such changes are based on the [upstream/dev](https://github.com/session-foundation/websites/tree/dev) branch and applied via a PR to [upstream/dev](https://github.com/session-foundation/websites/tree/dev) and the fork's [community](https://github.com/Aerilym/session-community-staking-portal/tree/community) branch.

**NOTE: Never merge the fork's `community` branch into the feature branch, the feature branch must remain based on upstream's `dev` branch to ensure cross-repo consistency**

The workflow for these features are as follows:
1. Checkout the [dev](https://github.com/session-foundation/websites/tree/dev) branch from [session-foundation/websites](https://github.com/session-foundation/websites/tree/dev)
2. Create a new feature branch using the naming convention `feature/*`
3. Create a PR on the community repo against the [community](https://github.com/Aerilym/session-community-staking-portal/tree/community) branch
4. Create a [new feature issue](https://github.com/Aerilym/session-community-staking-portal/issues/new/choose) if one does not exist, which will be used to track the PRs in both repos

Once the PR is approved and merged into the [community](https://github.com/Aerilym/session-community-staking-portal/tree/community) branch, a maintainer will make a PR to the [session-foundation/websites](https://github.com/session-foundation/websites/tree/dev) repo from that feature branch (never from the [community](https://github.com/Aerilym/session-community-staking-portal/tree/community) branch).

## Major Features

[Node Notifications](https://github.com/Aerilym/session-community-staking-portal/issues/1) - [feat/notifications](https://github.com/Aerilym/session-community-staking-portal/tree/feat/notifications)

[Hide Staked Nodes](https://github.com/Aerilym/session-community-staking-portal/issues/3) - [feat/hide-stakes](https://github.com/Aerilym/session-community-staking-portal/tree/feat/hide-stakes)


## Minor Features

[Custom Scrollbars](https://github.com/Aerilym/session-community-staking-portal/issues/7) - [feat/custom-scrollbar](https://github.com/Aerilym/session-community-staking-portal/tree/feat/custom-scrollbar)


## Minor Fixes

[Registration Stake Amount Validation](https://github.com/Aerilym/session-community-staking-portal/issues/10) - [fix/registration-min-stake](https://github.com/Aerilym/session-community-staking-portal/tree/fix/registration-min-stake)
