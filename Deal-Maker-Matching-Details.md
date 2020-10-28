## Deal Maker Matching Details

For our dex,we choose「Continuous Auction」matching mode.Continuous Auction means that we always take the first order of order books then matches one by one.The workflows were below:

First we sort our orders by price priority time priority.So after sort, the ask order list with lower price first,and the bid order list with higher price first.Then we can get two sorted two-dimensional array.

Next,match engine starts to match these two ordered order list.At this moment,we have two conditions:

 1. Two orders were all matched.All matched means that ask order gets capacity amount as it wanted and the bid orders gets SUDT amount as it wanted.The ask order's cell increase bought ckb but set cell data's ckb order amount 0, the bid order decrease capacity amount but increae cell data's sudt amount and set cell data's order sudt amount 0.After that, puts this two cell to outputs and also be removed from step one's list.
 2. Two orders were partially matched.This means only one direction's needs are met.For the matched done order, it is same as step one's flow.For the partially matched order, first it  change ckb amount and update cell data's order amount and current sudt amount, then remove original order cell in the list.At last puts new geneated cell to outputs.We use average price as deal price.

There is another thing to mention, when to stop match.After match, these last condtions need to stop match:

 1. Both order list were empty
 2. Ask order list is empty
 3. Bid Order List is empty
 4. First ask order price is greater than bid price

At Last,we need assembly transaction and send to chain.For transaction inputs struct,all join matched cells whether they fully done or partial deal will been added.For transaction outputs struct,fully done orders directly added to outputs,but partial dealed order must keep match.Until it can't match or become fully matched,then add the last state cell to outputs.
### example

 - origin order book

|ID| ask price| volume |ask order timestamp| ID|bid price | volume| bid order timestamp|
|-----|-------|--------|------- |-----|------| ---|----|
|A|10 udt/ckb|200|10:15:00|B|11 udt/ckb|100|10:15:00|
|C|12 udt/ckb|100| 10:14:00|D|10.6 udt/ckb|100|10:13:00|


|Cell ID|Cell A|Cell B|Cell D|
|---|---|-----|----|
|capacity|1000|2050|2060|
|data|500udt, 200, ask,10 udt/ckb|200udt, 100, bid, 11 udt/ckb| 300udt, 100, bid, 10.6 udt/ckb|
|lock|order cell|order cell|order cell|
|type| udt | udt|udt|



- after first match order book(A matched with B)

> deal price: (10 + 11)/2 = 10.5 udt/ckb

|ID| ask price| volume |ask order timestamp| ID|bid price | volume| bid order timestamp|
|-----|-------|--------|------- |-----|------| ---|----|
|A|10 udt/ckb|100|10:15:00|D|10.6 udt/ckb|100|10:13:00|
|C|12 udt/ckb|100| 10:14:00|

|Cell ID|Cell A|Cell B|Cell D|Dealmaker sUDT cell|
|---|---|-----|----|-----|
|capacity|2050|1000 - 1050 * f |2060| 1050 * f|
|data|(400 - 100 * f)udt, 100, ask,10 udt/ckb|300udt| 300udt, 100, bid, 10.6 udt/ckb| 100 *f|
|lock|order cell|order cell|order cell| secp256 lock script|
|type| udt | udt|udt| udt|

- after second match order book(remaining A matched with D)

> deal price:: D order price(10.6 udt/ckb)

|ID| ask price| volume |ask order timestamp| ID|bid price | volume| bid order timestamp|
|-----|-------|--------|------- |-----|------| ---|----|
|C|12 udt/ckb|100| 10:14:00|


|Cell ID|Cell A|Cell B|Cell D|Dealmaker sUDT cell|
|---|---|-----|----|-----|
|capacity|3110|1000 - 1050 * f|1000 - 1060 * f| 1050 * f + 1060 * f|
|data|(300 - 100 * f - 100 * f)udt|300udt| 400udt| 100 * f + 100 * f
|lock|order cell|order cell|order cell|secp256 lock script
|type| udt | udt|udt| udt|