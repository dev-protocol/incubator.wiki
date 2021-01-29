This page describes the technical steps for the author of an incubation project to claim the reward.

## tl;dr
1. Create a Khaos public signature with the author's GitHub personal access token
2. Authenticate with GitHub Market
3. Claim reward and authority

## Khaos
Create a Khaos public signature to keep your GitHub personal access token confidential.

The user enters the GitHub repository (Dapp should set this default value) and the GitHub personal access token to get a public signature through Khaos Kit JS.

## Authentication
Send an authentication transaction by calling `GitHubMarketIncubator.authenticate`.

The Khaos public signature is required as the second argument.

Once the authentication transaction is approved, you must wait for Khaos to complete the oraclize.

Use the Dev Kit JS to watch the "Metrics.Create" event to know when the oraclize is complete.

## Transfer
Upon successful authentication, the author can claim the transfer of authority for the Incubator's rewards and the Property.

The claim is completed by calling `GitHubMarketIncubator.finish`.

As the second argument, you need the Metrics contract address obtained at the time of authentication.