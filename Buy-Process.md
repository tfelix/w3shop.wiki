# Buy Process Description

This following diagrams are only valid for the `W3PaymentProcessorV1.sol` that only works for native ETH currency or ERC20 tokens without conversion functionality.

## Buy with native ETH

```mermaid
sequenceDiagram
actor B as Buyer
actor PR as PaymentReceiver
participant PP as PaymentProcessor
participant S as Shop
B->>PP: buyWithEther

PP->>S: getPaymentReceiver
S-->>PP: returns receiver addr
break when receiver is zero addr
  PP-->B: revert: "no receiver"
end

PP->>S: getAcceptedCurrency
S-->>PP: returns token addr of accepted currency or ETH constant
break when accepted currency is not ETH
  PP-->B: revert: "currency not accepted"
end
break when param sanity check fails
  PP-->B: revert: "invalid args"
end
break when merkle proof is invalid
  PP-->B: revert: "invalid proof"
end
break when not enough ETH was send
  PP-->B: revert: "invalid amount"
end

PP->>PR: forwards payed ETH
PP->>S: buy
S-->>B: Mints the items
```

## Buy with ERC20 token

```mermaid
sequenceDiagram
actor B as Buyer
actor PR as PaymentReceiver
participant T as ERC20 Token
participant PP as PaymentProcessor
participant S as Shop
B->>T: approve
T-->>B: allows the PaymentReceiver to spend X token

B->>PP: buyWithToken
PP->>S: getPaymentReceiver
S-->>PP: returns receiver addr
break when receiver is zero addr
  PP-->B: revert: "no receiver"
end

PP->>S: getAcceptedCurrency
S-->>PP: returns token addr of accepted currency or ETH constant
break when accepted currency is not token
  PP-->B: revert: "currency not accepted"
end
break when param sanity check fails
  PP-->B: revert: "invalid args"
end
break when merkle proof is invalid
  PP-->B: revert: "invalid proof"
end

PP->>T: safeTransferFrom
break when not enough tokens
  PP-->B: reverts
end
T-->>PR: Receives token

PP->>S: buy
S-->>B: Mints the items
```