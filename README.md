# Uptime probe

A scheduled GitHub workflow that checks `https://ci.mizugo.xyz/health/platform` from outside the
server. A run fails when the endpoint does not answer 200 after three attempts, and GitHub then
notifies the repository owner.
