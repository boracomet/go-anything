Fixture apps for `go` (internal/loop). Each workload spends its time in one function:

- `python/` and `ts/`: `count_primes` / `countPrimes` count primes by trial division. A sieve in
  Go counts the same and is much faster, so the loop ends with the unit switched on.
  `ports/right.go.txt` is a correct port, `ports/wrong.go.txt` counts the limit itself when it
  is prime.
- `python-slow/`: `score` sums character codes of a short string. Its port is correct and
  slower than the original on every machine (it adds the sum up 5000 times), so it stays off.

The tests copy a fixture into a temporary folder and hand `port/port.go` to a script agent that
copies one of the ports in; no coding agent is ever started.
