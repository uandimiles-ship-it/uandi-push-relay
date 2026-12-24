# uandi-push-relay

GitHub Actions schedule relay for app scheduled jobs (replaces Cloud Scheduler).
Each workflow calls the app's HTTPS function with a secret header.
Monthly keepalive prevents scheduled workflows from being disabled after 60 days.
