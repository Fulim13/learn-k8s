A rolling update, controlled by the readiness probe

maxSurge / maxUnavailable: Old Pods are swapped for new ones a few at a time, so the app stays running during the update. maxSurge is how many extra Pods can be added at once, and maxUnavailable is how many can be down at once.

The readiness probe is the safety lock: a new Pod only counts once it passes the readiness check.

If the new version never becomes ready, the update can't continue, so it stops and waits.

That stop is the safety feature doing its job, not something broken. The old Pods keep serving traffic in the meantime.

Break it on purpose: the rollout stops

```sh
kubectl describe deployment sample-app -n app | grep -A2 StrategyType
# StrategyType:           RollingUpdate (Old Pods are replaced with new ones gradually, so the app keeps running during an update.)
# MinReadySeconds:        0 (A new Pod counts as available as soon as it passes its readiness probe, with no extra waiting time.)
# RollingUpdateStrategy:  25% max unavailable, 25% max surge (max unavailable 25%: During the update, at most 1 of your 4 Pods can be missing. At least 3 are always running and serving users.max surge 25%: During the update, at most 1 extra Pod can be added. You can have up to 5 Pods for a short time (4 normal + 1 new).)

kubectl set image deployment/sample-app \
  sample-app="<registry>/<image>:does-not-exist" -n app

kubectl rollout status deployment/sample-app --timeout=60s -n app

kubectl get pods -n app

kubectl rollout undo deployment/sample-app -n app
```

At first the new Pod shows ErrImagePull, then it changes to ImagePullBackOff. The new Pod is stuck because its image can't be downloaded, but the old Pod is still running and serving traffic, so the app is not down.
