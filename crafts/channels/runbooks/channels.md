# Run-book: channels (the channels craft's verbs) — script `crafts/channels/scripts/channels.py`, d-work #682
# sections: Subscribe, Read, Post, Breach, Subscriptions, Route

The channels craft's four verbs, run through the core runner as `channels:channels` from the git root, which records
an event in `<runbooks>/events/channels-channels.jsonl`. The instance file `<instance>/channels.local.txt` names the
channels clone (`clone: <path>`, outside this checkout's tracked tree) and this system (`system: <name>`, default the
checkout's directory name). No step pushes: a post leaves the clone on a branch, and its push and pull request are separate acts.

```text
dyad runbook list channels:channels
URL=<channels repository> dyad runbook run channels:channels subscribe
dyad runbook run channels:channels read
CHANNEL=<channel> KIND=<kind> ID=<id> BODY=<file> [ATTACH="<file> …"] dyad runbook run channels:channels post
dyad runbook run channels:channels breach
CHANNEL=<channel>|'*' UNIT=<unit> [RING=ring] dyad runbook run channels:channels sub
CHANNEL=<channel>|'*' UNIT=<unit> dyad runbook run channels:channels unsub
[CHANNEL=<channel>] dyad runbook run channels:channels subscriptions
HOME_UNIT=<home> ROW=<id> CLASS=breach|candidate|note ITEMS="<path> …" dyad runbook run channels:channels route
```

## Subscribe
Clone the channels repository into the `clone:` path, or fetch it when the clone exists:
```dyad-cmd
name: subscribe
class: reversible
role: any
undo: remove the clone at the `clone:` path
postcondition: dyad/bin/dyad-python crafts/channels/scripts/channels.py subscribed "$URL"
scope: the `clone:` path (write); nothing in this checkout

dyad/bin/dyad-python crafts/channels/scripts/channels.py subscribe "$URL"
```

## Read
Print each message new since this unit's last read, by each channel's `monitor` slot; run at session start:
```dyad-cmd
name: read
class: read-only
role: any
undo: none
postcondition: none
scope: the clone (read, a fast-forward pull); the marker under this checkout's git common dir

dyad/bin/dyad-python crafts/channels/scripts/channels.py read
```

## Post
Check a post with the guard, print it whole and write it, with any `ATTACH` files beside it, on a branch of the clone;
nothing is pushed. It is
pushed, and its pull request opened, only after the operator's posting `Y` (`playbooks/channel-post.md` P5–P7):
```dyad-cmd
name: post
class: reversible
role: any
undo: delete branch post/$ID in the clone
postcondition: dyad/bin/dyad-python crafts/channels/scripts/channels.py posted "$CHANNEL" "$ID"
scope: <clone>/channels/$CHANNEL/<system>/$ID.md and its attachments in $ID/ (write, on a new branch)

dyad/bin/dyad-python crafts/channels/scripts/channels.py post "$CHANNEL" "$KIND" "$ID" "$BODY" ${ATTACH:+--attach $ATTACH}
```

## Breach
Each guard finding on a message another system sent, with the line its incident row needs; it records nothing:
```dyad-cmd
name: breach
class: read-only
role: any
undo: none
postcondition: none
scope: the clone (read)

dyad/bin/dyad-python crafts/channels/scripts/channels.py breach ${SYSTEM:+"$SYSTEM"}
```

## Subscriptions
Which units, beside the home, receive what the watcher routes: one row of `<instance>/d-work/channels/subscriptions.md`
per unit and channel (`*` for every channel), written by the unit itself and landed as a ledger-only commit. A
subscription routes information and carries no authority (steward d-work #20):
```dyad-cmd
name: sub
class: reversible
role: any
undo: CHANNEL=$CHANNEL UNIT=$UNIT dyad runbook run channels:channels unsub
postcondition: dyad/bin/dyad-python crafts/channels/scripts/channels.py subscriptions "$CHANNEL" | grep -q "^$UNIT"
scope: <instance>/d-work/channels/subscriptions.md (write, landed on main)

dyad/bin/dyad-python crafts/channels/scripts/channels.py sub "$CHANNEL" "$UNIT" ${RING:+ring} && dyad/bin/dyad dwork land "${DYAD_INSTANCE:-agent-corpus}/d-work/channels/subscriptions.md" -m "channels: $UNIT subscribes to $CHANNEL"
```

```dyad-cmd
name: unsub
class: reversible
role: any
undo: CHANNEL=$CHANNEL UNIT=$UNIT dyad runbook run channels:channels sub
postcondition: ! dyad/bin/dyad-python crafts/channels/scripts/channels.py subscriptions "$CHANNEL" | grep -q "^$UNIT"
scope: <instance>/d-work/channels/subscriptions.md (write, landed on main)

dyad/bin/dyad-python crafts/channels/scripts/channels.py unsub "$CHANNEL" "$UNIT" && dyad/bin/dyad dwork land "${DYAD_INSTANCE:-agent-corpus}/d-work/channels/subscriptions.md" -m "channels: $UNIT unsubscribes from $CHANNEL"
```

```dyad-cmd
name: subscriptions
class: read-only
role: any
undo: none
postcondition: none
scope: <instance>/d-work/channels/subscriptions.md (read)

dyad/bin/dyad-python crafts/channels/scripts/channels.py subscriptions ${CHANNEL:+"$CHANNEL"}
```

## Route
Post the watcher's classified items to the home's inbox and to every unit subscribed to their channels, by code: the
home gets a report for a breach or a candidate and a notice for a note; a subscriber gets a notice, or a report when
its row rings. One `dyad inbox post` per kind, landed as a ledger-only commit; the body names paths and never quotes:
```dyad-cmd
name: route
class: reversible
role: any
undo: none; an inbox message is append-only, and a wrong one is answered by a corrected notice
postcondition: dyad/bin/dyad inbox list "$HOME_UNIT" | grep -q "channels watcher"
scope: <instance>/d-work/inbox/ of the home and each subscriber (write, landed on main)

dyad/bin/dyad-python crafts/channels/scripts/channels.py route "$HOME_UNIT" "$ROW" "$CLASS" $ITEMS
```
