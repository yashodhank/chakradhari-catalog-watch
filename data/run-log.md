# Chakradhari catalog monitor run log

## 2026-09-15T05:12:04Z

- Run ID: 20260915T051204Z
- Result: Partial enrichment baseline; catalog listing coverage complete across discovered navigation categories.
- Comparison: No earlier successful snapshot exists. No additions, removals, restocks, or price changes are asserted.
- Active products: 1,731
- In stock: 1,723
- Out of stock: 8
- Currency detected: INR (₹)
- Category coverage: 144/144 successful
- Product detail enrichment: 1/1731 product pages inspected; category-card fields are present for all rows.
- Pagination discovered: 0 public pagination links; category result grids exposed their listed products directly.
- Access errors: robots.txt and sitemap.xml could not be retrieved because direct text/XML navigation was blocked.
- Evidence: https://www.chakradhari.com/ and the source/product URLs retained in sources.json and current-products.csv.

This baseline must not be used to infer removals. A product is only confirmed removed after two consecutive successful full catalog scans.

## 2026-09-15T07:17:46Z

- Run ID: 20260915T071746Z
- Result: Successful validation of the same-day category snapshot; detail enrichment remains partial.
- Comparison: No meaningful changes detected. This is not an independent full-detail snapshot and cannot advance removal streaks.
- Active products: 1,731
- In stock: 1,723
- Out of stock: 8
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Currency detected: INR (₹)
- Category coverage: 144/144 successful in the underlying same-day snapshot.
- Product detail enrichment: 1/1731 pages.
- Access errors: robots.txt and sitemap.xml remained unavailable to the public crawler; homepage/navigation was reachable.
- Evidence: https://www.chakradhari.com/ and per-row source URLs.

Removal state was deliberately unchanged because the crawl is partial.

## 2026-09-16 08:26 IST — partial crawl

- Run ID: `2026-09-16T02:56:33Z-partial`
- Result: Partial; no reliable whole-catalog comparison
- Previous active snapshot retained: 1,731 products
- Snapshot stock totals retained: 1,723 in stock; 8 out of stock
- Public pages successfully checked: homepage and Copper Bracelet category
- Directly re-observed unchanged products recorded: 9
- Homepage prices checked: unchanged for the directly verified sample
- Access errors: `robots.txt`, `sitemap.xml`
- Missing/removal streaks advanced: no
- Change events appended: 0
- Evidence: https://www.chakradhari.com/ ; https://www.chakradhari.com/categories/copper-bracelet-1

## 2026-09-17T03:10:49Z

- Run ID: 20260917T031049Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,861
- In stock: 1,847
- Out of stock: 14
- Added: 130; suspected removals: 3; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 143/137
- Access errors: 6
- Currency detected: INR
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml


### Same-run repair note

Six sitemap-listed Rudraksha URLs whose detail pages were malformed or returned HTTP 404 were retained as active catalog entries with unknown stock/price, because the complete product sitemap still lists them. The three products absent from today's sitemap remain suspected removals (missing streak 1); the internal rerun did not advance them to confirmed removal.

## 2026-09-18T03:09:13Z

- Run ID: 20260918T030913Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,862
- Active products: 1,864
- In stock: 1,844
- Out of stock: 14
- Added: 0; suspected removals: 2; confirmed removals: 3; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 66/66
- Access errors: 0
- Currency detected: INR
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-19T02:57:19Z

- Run ID: 20260919T025719Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,842
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 69/69
- Access errors: 0
- Currency detected: INR
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-20T03:03:12Z

- Run ID: 20260920T030312Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1863
- Active products: 1864
- In stock: 1844
- Out of stock: 14
- Stock unknown: 6
- Added: 2; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/9
- Access errors: 0
- Currency detected: INR
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-21T02:36:16Z

- Run ID: 20260921T023616Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,843
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 78/78
- Access errors: 0
- Currency detected: INR
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-22T02:41:07Z

+- Run ID: `20260922T024107Z`
+- Result: Partial crawl; no reliable whole-catalog comparison.
+- Previous active snapshot retained: 1863 products
+- In stock: 1843; out of stock: 14; stock unknown: 6
+- Homepage products directly re-observed: 47
+- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 2.
+- Product sitemap, sitemap index, and robots.txt were inaccessible (HTTP 403 / browser client blocked).
+- Missing/removal streaks advanced: no
+- Currency detected: INR (₹)
+- Evidence: https://www.chakradhari.com/ and directly verified product URLs for price changes.
+
## 2026-09-23T07:52:08Z

- Run ID: 20260923T075208Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,835
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 89.
- Detail pages attempted/succeeded: 89/89
- Access errors: 0
- Currency detected: INR
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T03:14:42Z

- Run ID: 20260924T031442Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,835
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 95.
- Detail pages attempted/succeeded: 100/100
- Access errors: 0
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T03:19:08Z

- Run ID: 20260924T031908Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 15
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 7.
- Detail pages attempted/succeeded: 263/263
- Access errors: 0
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 183
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T03:22:30Z

- Run ID: 20260924T032230Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 15
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 81/81
- Access errors: 0
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T03:26:43Z

- Run ID: 20260924T032643Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,833
- Out of stock: 16
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 80/80
- Access errors: 0
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T04:48:26Z

- Run ID: 20260924T044826Z
- Result: Successful complete sitemap comparison with targeted detail refresh.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,836
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 3; price changes: 0.
- Detail pages attempted/succeeded: 1000/1000
- Access errors: 0
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T04:52:00Z

- Run ID: 20260924T045200Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 429/423
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T04:54:38Z

- Run ID: 20260924T045438Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 6/0
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T05:29:53Z

- Run ID: 20260924T052953Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T05:31:10Z

- Run ID: 20260924T053110Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T05:33:49Z

- Run ID: 20260924T053349Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T05:34:27Z

- Run ID: 20260924T053427Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-24T07:42:12Z

- Run ID: 20260924T074212Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 14/8
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-25T08:01:29Z

- Run ID: 20260925T080129Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 398/392
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T07:53:46Z

- Run ID: 20260926T075346Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,836
- Out of stock: 13
- Added: 2; suspected removals: 0; confirmed removals: 1; restocks: 1; price changes: 0.
- Detail pages attempted/succeeded: 1849/1843
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T15:18:35Z

- Run ID: 20260926T151835Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 2; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T15:53:04Z

- Run ID: 20260926T155304Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T15:57:00Z

- Run ID: 20260926T155700Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T16:03:53Z

- Run ID: 20260926T160353Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T16:23:55Z

- Run ID: 20260926T162355Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T16:28:05Z

- Run ID: 20260926T162805Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T16:30:38Z

- Run ID: 20260926T163038Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-26T16:34:30Z

- Run ID: 20260926T163430Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 1058/1052
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T08:24:46Z

- Run ID: 20260927T082446Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 872/866
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T15:15:48Z

- Run ID: 20260927T151548Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T15:31:58Z

- Run ID: 20260927T153158Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T15:33:21Z

- Run ID: 20260927T153321Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T15:34:16Z

- Run ID: 20260927T153416Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T15:40:34Z

- Run ID: 20260927T154034Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T16:12:04Z

- Run ID: 20260927T161204Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T20:38:55Z

- Run ID: 20260927T203855Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-27T20:43:02Z

- Run ID: 20260927T204302Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-28T08:50:03Z

- Run ID: 20260928T085003Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 14/8
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-29T08:47:32Z

- Run ID: 20260929T084732Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,866
- In stock: 1,838
- Out of stock: 13
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 86/80
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-09-30T08:47:09Z

- Run ID: 20260930T084709Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,865
- In stock: 1,837
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 47/41
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-01T09:10:40Z

- Run ID: 20261001T091040Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,865
- In stock: 1,836
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 19/13
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-02T08:44:09Z

- Run ID: 20261002T084409Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,837
- Out of stock: 14
- Added: 1; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 15/9
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-03T08:22:21Z

- Run ID: 20261003T082221Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,837
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-04T08:36:42Z

- Run ID: 20261004T083642Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,837
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 2.
- Detail pages attempted/succeeded: 10/4
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-05T09:18:58Z

- Run ID: 20261005T091858Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,837
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 2.
- Detail pages attempted/succeeded: 10/4
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-06T09:09:52Z

- Run ID: 20261006T090952Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,866
- In stock: 1,837
- Out of stock: 14
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-07T08:58:54Z

- Run ID: 20261007T085854Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,865
- In stock: 1,836
- Out of stock: 14
- Added: 0; suspected removals: 2; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 26/20
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-08T09:13:21Z

- Run ID: 20261008T091321Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,836
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 25/19
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-09T09:22:21Z

- Run ID: 20261009T092221Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,836
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-10T08:43:05Z

- Run ID: 20261010T084305Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,864
- In stock: 1,837
- Out of stock: 12
- Added: 1; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 15/9
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-11T09:06:58Z

- Run ID: 20261011T090658Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,836
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 6/0
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-12T09:30:18Z

- Run ID: 20261012T093018Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,836
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 11/5
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-13T09:36:34Z

- Run ID: 20261013T093634Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,836
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 18/12
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-14T07:50:18Z

- Run ID: 20261014T075018Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,865
- In stock: 1,838
- Out of stock: 12
- Added: 2; suspected removals: 3; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 52/46
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-15T07:36:25Z

- Run ID: 20261015T073625Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,868
- In stock: 1,841
- Out of stock: 12
- Added: 6; suspected removals: 6; confirmed removals: 3; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 76/70
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-16T07:23:13Z

- Run ID: 20261016T072313Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,867
- In stock: 1,840
- Out of stock: 12
- Added: 5; suspected removals: 5; confirmed removals: 6; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 78/72
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-17T07:04:56Z

- Run ID: 20261017T070456Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,863
- In stock: 1,836
- Out of stock: 12
- Added: 1; suspected removals: 2; confirmed removals: 5; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 87/81
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-17T18:54:39Z

- Run ID: 20261017T185439Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,837
- Out of stock: 12
- Added: 3; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 38.
- Detail pages attempted/succeeded: 119/113
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-17T22:18:16Z

- Run ID: 20261017T221816Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,837
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 119/113
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-17T22:19:00Z

- Run ID: 20261017T221900Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,837
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 119/113
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-18T02:38:37Z

- Run ID: 20261018T023837Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,837
- Out of stock: 12
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 30.
- Detail pages attempted/succeeded: 1113/1107
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-18T07:19:38Z

- Run ID: 20261018T071938Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,836
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 136.
- Detail pages attempted/succeeded: 757/751
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-19T07:57:56Z

- Run ID: 20261019T075756Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,836
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 73/67
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-20T07:48:01Z

- Run ID: 20261020T074801Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,836
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 75/69
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-21T07:51:51Z

- Run ID: 20261021T075151Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,836
- Out of stock: 13
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-22T07:47:41Z

- Run ID: 20261022T074741Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,835
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-23T07:46:51Z

- Run ID: 20261023T074651Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,835
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 34/28
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-24T07:28:39Z

- Run ID: 20261024T072839Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,864
- In stock: 1,835
- Out of stock: 14
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 48/42
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-25T07:42:22Z

- Run ID: 20261025T074222Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 0; suspected removals: 1; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 17/11
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-26T07:58:05Z

- Run ID: 20261026T075805Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 1; suspected removals: 1; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 16/10
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-27T08:06:25Z

- Run ID: 20261027T080625Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,833
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 38/32
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-28T08:46:56Z

- Run ID: 20261028T084656Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,833
- Out of stock: 14
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 104/98
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-29T08:42:29Z

- Run ID: 20261029T084229Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,863
- In stock: 1,834
- Out of stock: 14
- Added: 1; suspected removals: 2; confirmed removals: 0; restocks: 0; price changes: 11.
- Detail pages attempted/succeeded: 214/208
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-30T08:48:55Z

- Run ID: 20261030T084855Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,830
- Out of stock: 16
- Added: 0; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 171/165
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-10-31T08:36:37Z

- Run ID: 20261031T083637Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,863
- In stock: 1,831
- Out of stock: 16
- Added: 2; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 39.
- Detail pages attempted/succeeded: 149/143
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-01T09:27:24Z

- Run ID: 20261101T092724Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,877
- In stock: 1,844
- Out of stock: 17
- Added: 15; suspected removals: 15; confirmed removals: 1; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 295/289
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-02T09:42:55Z

- Run ID: 20261102T094255Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,872
- In stock: 1,839
- Out of stock: 17
- Added: 10; suspected removals: 10; confirmed removals: 15; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 142/136
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-03T09:46:27Z

- Run ID: 20261103T094627Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 17
- Added: 0; suspected removals: 0; confirmed removals: 10; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 265/259
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-04T09:33:35Z

- Run ID: 20261104T093335Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 17
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 203/197
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-05T09:40:50Z

- Run ID: 20261105T094050Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 17
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 189/183
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-06T09:35:23Z

- Run ID: 20261106T093523Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 153/147
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-07T08:59:17Z

- Run ID: 20261107T085917Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 6.
- Detail pages attempted/succeeded: 97/91
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-08T09:16:14Z

- Run ID: 20261108T091614Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 1; price changes: 1.
- Detail pages attempted/succeeded: 76/70
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-09T09:59:03Z

- Run ID: 20261109T095903Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 6/0
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-10T10:09:05Z

- Run ID: 20261110T100905Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 64/58
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-11T09:39:41Z

- Run ID: 20261111T093941Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,829
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 115/109
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-12T09:59:36Z

- Run ID: 20261112T095936Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,862
- In stock: 1,828
- Out of stock: 19
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 144/138
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-13T09:47:59Z

- Run ID: 20261113T094759Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,825
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 73/67
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-14T09:11:10Z

- Run ID: 20261114T091110Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,825
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 24.
- Detail pages attempted/succeeded: 63/57
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-15T09:40:03Z

- Run ID: 20261115T094003Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,825
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 67/61
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-16T09:57:53Z

- Run ID: 20261116T095753Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,825
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-17T10:54:26Z

- Run ID: 20261117T105426Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,825
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-18T10:25:17Z

- Run ID: 20261118T102517Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,825
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 5.
- Detail pages attempted/succeeded: 12/6
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-19T10:32:59Z

- Run ID: 20261119T103259Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,826
- Out of stock: 21
- Added: 1; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 13/7
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-20T10:13:55Z

- Run ID: 20261120T101355Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,862
- In stock: 1,826
- Out of stock: 21
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 6.
- Detail pages attempted/succeeded: 18/12
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-21T09:59:25Z

- Run ID: 20261121T095925Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,861
- Active products: 1,861
- In stock: 1,824
- Out of stock: 22
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 9.
- Detail pages attempted/succeeded: 48/42
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-22T09:59:31Z

- Run ID: 20261122T095931Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,825
- Out of stock: 22
- Added: 1; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-23T10:58:00Z

- Run ID: 20261123T105800Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,862
- Active products: 1,862
- In stock: 1,825
- Out of stock: 22
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 6/0
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-24T12:44:33Z

- Run ID: 20261124T124433Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,827
- Out of stock: 22
- Added: 2; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-25T11:30:48Z

- Run ID: 20261125T113048Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,827
- Out of stock: 22
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 11/5
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-26T11:12:40Z

- Run ID: 20261126T111240Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,827
- Out of stock: 22
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 12/6
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-27T11:04:51Z

- Run ID: 20261127T110451Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,864
- In stock: 1,827
- Out of stock: 22
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 11/5
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-28T10:41:15Z

- Run ID: 20261128T104115Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,864
- In stock: 1,828
- Out of stock: 21
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 1; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-29T10:45:13Z

- Run ID: 20261129T104513Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,827
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-11-30T11:57:58Z

- Run ID: 20261130T115758Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,866
- In stock: 1,830
- Out of stock: 21
- Added: 2; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 6.
- Detail pages attempted/succeeded: 17/11
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-01T19:39:11Z

- Run ID: 20261201T193911Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,865
- In stock: 1,829
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 3.
- Detail pages attempted/succeeded: 21/15
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-03T00:46:56Z

- Run ID: 20261203T004656Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,865
- In stock: 1,829
- Out of stock: 21
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 11/5
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-04T03:23:31Z

- Run ID: 20261204T032331Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,865
- In stock: 1,828
- Out of stock: 22
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-05T10:57:56Z

- Run ID: 20261205T105756Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,867
- In stock: 1,829
- Out of stock: 23
- Added: 2; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-06T10:38:50Z

- Run ID: 20261206T103850Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,828
- Out of stock: 23
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 6/0
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-07T11:50:49Z

- Run ID: 20261207T115049Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,864
- Active products: 1,866
- In stock: 1,829
- Out of stock: 22
- Added: 0; suspected removals: 2; confirmed removals: 0; restocks: 1; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-08T13:29:41Z

- Run ID: 20261208T132941Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,831
- Out of stock: 20
- Added: 2; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 25.
- Detail pages attempted/succeeded: 59/53
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-09T15:10:39Z

- Run ID: 20261209T151039Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,831
- Out of stock: 20
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 59/53
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-10T17:02:01Z

- Run ID: 20261210T170201Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,866
- In stock: 1,831
- Out of stock: 20
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 11/5
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-11T18:27:11Z

- Run ID: 20261211T182711Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,865
- Active products: 1,865
- In stock: 1,830
- Out of stock: 20
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-12T17:05:42Z

- Run ID: 20261212T170542Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,865
- In stock: 1,830
- Out of stock: 20
- Added: 0; suspected removals: 2; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-13T16:19:12Z

- Run ID: 20261213T161912Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,830
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-14T17:45:49Z

- Run ID: 20261214T174549Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,830
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-15T21:55:28Z

- Run ID: 20261215T215528Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,863
- Active products: 1,863
- In stock: 1,830
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 7/1
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-16T13:37:24Z

- Run ID: 20261216T133724Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,833
- Out of stock: 18
- Added: 3; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-17T08:40:42Z

- Run ID: 20261217T084042Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,866
- Active products: 1,866
- In stock: 1,833
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 10/4
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-18T08:34:17Z

- Run ID: 20261218T083417Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,870
- Active products: 1,870
- In stock: 1,837
- Out of stock: 18
- Added: 4; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 14/8
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-19T08:14:47Z

- Run ID: 20261219T081447Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,871
- Active products: 1,875
- In stock: 1,842
- Out of stock: 18
- Added: 5; suspected removals: 4; confirmed removals: 0; restocks: 0; price changes: 18.
- Detail pages attempted/succeeded: 61/55
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-20T08:30:12Z

- Run ID: 20261220T083012Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,872
- Active products: 1,872
- In stock: 1,839
- Out of stock: 18
- Added: 1; suspected removals: 0; confirmed removals: 4; restocks: 0; price changes: 3.
- Detail pages attempted/succeeded: 67/61
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-21T09:18:36Z

- Run ID: 20261221T091836Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,872
- Active products: 1,872
- In stock: 1,840
- Out of stock: 17
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 1; price changes: 2.
- Detail pages attempted/succeeded: 12/6
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-22T09:17:25Z

- Run ID: 20261222T091725Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,869
- Active products: 1,872
- In stock: 1,840
- Out of stock: 17
- Added: 0; suspected removals: 3; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 10/4
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-23T08:56:24Z

- Run ID: 20261223T085624Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,870
- Active products: 1,872
- In stock: 1,841
- Out of stock: 16
- Added: 3; suspected removals: 2; confirmed removals: 3; restocks: 0; price changes: 6.
- Detail pages attempted/succeeded: 36/30
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-24T09:04:21Z

- Run ID: 20261224T090421Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,871
- Active products: 1,871
- In stock: 1,840
- Out of stock: 16
- Added: 1; suspected removals: 0; confirmed removals: 2; restocks: 0; price changes: 16.
- Detail pages attempted/succeeded: 80/74
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-25T09:16:19Z

- Run ID: 20261225T091619Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,842
- Out of stock: 16
- Added: 2; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 57/51
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-26T08:51:56Z

- Run ID: 20261226T085156Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,842
- Out of stock: 16
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 56/50
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-27T09:05:59Z

- Run ID: 20261227T090559Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,842
- Out of stock: 16
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-28T10:02:22Z

- Run ID: 20261228T100222Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,841
- Out of stock: 17
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 8/2
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-29T09:47:59Z

- Run ID: 20261229T094759Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,841
- Out of stock: 17
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 11/5
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-30T09:39:24Z

- Run ID: 20261230T093924Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,872
- Active products: 1,873
- In stock: 1,840
- Out of stock: 18
- Added: 0; suspected removals: 1; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 21/15
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2026-12-31T09:40:09Z

- Run ID: 20261231T094009Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,872
- Active products: 1,872
- In stock: 1,839
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 1; restocks: 0; price changes: 1.
- Detail pages attempted/succeeded: 22/16
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2027-01-01T09:58:17Z

- Run ID: 20270101T095817Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,840
- Out of stock: 18
- Added: 1; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 0.
- Detail pages attempted/succeeded: 9/3
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml

## 2027-01-02T09:25:43Z

- Run ID: 20270102T092543Z
- Result: Partial detail refresh; complete product-sitemap catalog boundary.
- Product sitemap URLs: 1,873
- Active products: 1,873
- In stock: 1,840
- Out of stock: 18
- Added: 0; suspected removals: 0; confirmed removals: 0; restocks: 0; price changes: 2.
- Detail pages attempted/succeeded: 14/8
- Access errors: 6
- Currency detected: INR
- Currency-mismatched localized prices ignored: 0
- Localized price observations repaired from compatible structured data: 0
- Evidence: https://www.chakradhari.com/sitemap/products/1.xml
