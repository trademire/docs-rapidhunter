# Custom Scoring

By default, Rapid Hunter scores each asset by how far its actual budget is from its target budget, then scans assets in score order. Custom scoring lets you override that with your own partitioning and within-partition sort by any metric.

Default scoring of each asset is done by checking out the distance between actual budget (including amount held and orders) and target budget, therefore prioritizing some assets than others in a given round when distributing the available resources/budget. This behaviour can be customized via custom scoring structure defined below, in which users can define partitioning/grouping and scoring within group according to metrics defined earlier. This structure is in charge of these customizations.

```jsonc
"scoringCustom": {                    // Structure for custom scoring
  "enabled": true,                    // Enable custom scoring (true), otherwise (false) disabled
  "partition": {                      // Partitioning strategy for dividing all assets into pieces/groups
      "enabled": true,                // Enable partitioning
      "sortBy": "budget.sumTarget",   // Use "budget.sumTarget" metric value of an asset for partitioning
      "sortIn": "desc",               // Use descending order (namely "desc"), otherwise ascending order (namely "asc") when using "budget.sumTarget" values for partitioning
      "pieces": 5,                    // Total of 5 pieces/partitions
      "pieceUnknown": 5,              // Place exclusively unknown values in the 5th partition (or it can be placed to the first piece, namely 1)
      "intervals": "auto"             // Based on range of "budget.sumTarget" values, divide automatically assets into 4 equal intervals (excluding one piece for unknowns). For custom specification of intervals, one can define four specific intervals i.e., [0, 10.0, 1000.0, 1000000.0] for five pieces 
  },
  "sortBy": "balance.converted_total",  // Within each piece/partition, sort assets by their "balance.converted_total" metric value
  "sortIn": "asc",                      // Use ascending order (namely "asc"), otherwise descending order (namely "desc") for sorting within the piece
  "sortUnknownLast": true,              // Assets with unknown sorting values should be placed to the end (true), otherwise beginning (false)
  "tags": {                             // In addition to custom partitioning and sorting for all assets, assets with specific tags could be exlusively handled with this structure
      "special": {                      // Define a scoring rule for assets tagged as "special"
          "enabled": true,                      // Enable this rule
          "piece": 1,                           // Place all tagged assets exclusively into piece 1 (piece 5 holds unknown partition values, and tag pieces sit at the beginning or the end of the range)
          "sortBy": "balance.converted_total",  // Within piece 1, use "balance.converted_total" metric value for sorting these assets
          "sortIn": "asc",                      // Use ascending order (namely "asc"), otherwise descending order (namely "desc") when using "balance.converted_total" values for sorting
          "sortUnknownLast": true               // Assets with unknown sorting values should be placed to the end (true), otherwise beginning (false)
      }
  }
},
```

As seen in the structure above, for the assets tagged as "special", we have placed them exclusively in piece/partition number 1, and observe that assets with no partition value are placed in number 5. Therefore, pieces of 2-4 are effectively used to perform custom scoring for the rest of assets in the exchange. When custom scoring is enabled, the strategy needs to initially measure the values of metrics used in the first round of competition (otherwise unexpected behaviour), therefore no action is expected to be performed. In the following rounds, the strategy perform its usual state check for each asset, and simultaneously updating the value of these metrics for custom scoring. Based on these updated values of these metrics, assets are ordered in the beginning of each round.

### What you may leave out

- **`partition.pieces` is required while `partition.enabled` is true**, and must be between 2 and 20. One piece is also the unknown piece, so a single piece leaves nothing for the rest of the assets - or for a tag - to sit in.
- **`partition.intervals` accepts either form.** `"auto"` divides the range evenly; an array of increasing numbers sets the boundaries by hand, and needs `pieces - 2` of them.
- **A tag entry needs only `piece` and `sortBy`.** `enabled` is on unless you write `false`, `sortIn` is descending, and `sortUnknownLast` places unknowns at the end. Two tags sharing a piece must still agree on all three.

> Note: with custom scoring enabled, the first round after a process restart performs measurements only and takes no actions. See [Architecture › Custom scoring](150-architecture.md#custom-scoring) for why.

