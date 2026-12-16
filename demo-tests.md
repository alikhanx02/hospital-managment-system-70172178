# Hospital Patient Management System demo tests

Use the [build instructions](README.md) in a fresh copy with no backend/patients.txt. Keep the server running except during the restart test. Use fictional data only. Run the tests in order. Wait for each dashboard update before continuing.

## Registration and search

1. Open http://localhost:8080. All four counters should be zero. Click **Treat next patient**. Expect “No patients are waiting” and unchanged counts.
2. Enter Sara, 151, Flu. The browser should block submission. Repeat with age 0 and with a blank name.
3. Use **Add patient** once per row, in this order.

| Name | Age | Disease | Expected ID | BST height after adding |
| --- | --- | --- | --- | --- |
| Sara | 30 | Flu | 1 | 1 |
| Ali | 22 | Cold | 2 | 2 |
| Zain | 40 | Cough | 3 | 2 |

4. Expect three waiting, none treated. The queue and **Order added** table should show Sara, Ali, Zain. **A to Z** should show Ali, Sara, Zain. Check that Sara remains at FRONT.
5. Search by name for `aLI` (ID 2), then `Al` (No patient found). Search by ID for `3` (Zain) and `99` (No patient found).

## Treatment and persistence

1. Click **Treat next patient** once. Sara should be Treated, Ali at FRONT and Sara at TOP.
2. Click again. Expect total 3, waiting 1, treated 2 and height 2. History should show Ali above Sara. Zain should be the only waiting patient. Repeat the search for Ali to see the updated status.
3. Stop with Ctrl+C, restart from the same backend directory and reload the page. Check the same counts, queue and history. The default table returns to registration order.
4. Add `ali`, age `28`, disease `Headache`. Expect ID 4. Search by name for `ALI`. Expect treated ID 2 and waiting ID 4. The sorted IDs should be 2, 4, 1, 3.
5. Treat twice to process Zain and then ID 4. Expect history IDs 4, 3, 2, 1. One more click should report an empty queue without altering history.

## Direct API checks

In a second PowerShell window after step 5, run each command separately.

```powershell
curl.exe -i -d "name=Demo&age=151&disease=Cold" http://localhost:8080/api/add
curl.exe -i -X POST -H "Content-Length: 0" http://localhost:8080/api/treat
curl.exe -s http://localhost:8080/api/stats
```

Expect HTTP 400 for both POST requests. The first reports invalid patient details and the second reports no waiting patients. Stats should still be `{"total":4,"waiting":0,"treated":4,"treeHeight":3}`.
