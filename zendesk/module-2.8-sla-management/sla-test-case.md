# SLA Test Case

## Test objective
Verify that a newly created ticket matching the custom policy conditions receives the intended SLA policy.

## Test ticket
| Field | Test value |
|---|---|
| Requester | John Doe (training account user) |
| Subject | [SLA TEST 2] ETH deposit not credited - High Priority |
| Type | Incident |
| Priority | High |
| Assignee / Group | Support |
| Status | Open |
| Tag | sla_training_test |

## Fictional ticket description
Hello Support Team,

I recently transferred ETH to my wallet, but the deposit has not been credited to my account.

The transaction appears to have been successfully processed on the Ethereum network, but my wallet balance has not been updated.

Please investigate the transaction and verify whether there is an issue with the deposit processing.

Transaction details:
- Asset: ETH
- Network: Ethereum (ERC-20)
- Issue: Deposit not credited
- Transaction status: Successful

This issue is affecting my ability to access and use my funds. Please investigate and provide an update as soon as possible.

Thank you.

## Validation procedure
1. Create a new ticket using the test values above.
2. Submit the ticket as Open.
3. Open the saved ticket.
4. Expand the ticket Events.
5. Inspect the SLA policy event.

## Observed result
**PASS — custom SLA policy applied.**

The ticket Events displayed:

> SLA Policy — Crypto Support - High Priority SLA

This confirms that the custom policy was applied to the newly created matching test ticket.

## Important distinction
The successful event confirms policy application. It does not, by itself, prove that every metric has elapsed, been fulfilled or breached. Those outcomes require observing the ticket and its SLA metric state over time.

## Data handling
The requester name and transaction scenario are training examples. No real transaction hash, wallet address, seed phrase, account identifier or customer record is included.