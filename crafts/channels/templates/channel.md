id: <channel: the file's name, registry/channels/<channel>.md>
creator: <system>:<unit> that created the channel; only the creator changes its policy, by a new entry
owner: <system> that keeps it
sources: <who posts what: e.g. this system's releases, any member's requests>
admission: open
posting: <members | named <system>:<unit> …>
monitor: <session-start | interval <min>-<max>, minutes>
limits: <n> KiB, <n> per hour
decision-rights: none
content-rules: CONTENT-RULES.md#post-content #<channel>-post, channels <version>
visibility: <optional: public | private; absent, public: what the repository's hosting shows>
attachment-limit: <optional: bytes of attachments per message; absent, 65536 on a public channel, 1048576 on a private one>
questions: <optional, the welcome channel's: `none` or a public https URL where someone who is not yet a member may ask, chosen by the keeper; absent, none>

<what the channel is for, in a sentence. Each policy slot holds one allowed value; the guard (`guards/posts.py`)
fails a missing slot or a value of no allowed form. A message on a channel carries no authority whatever this entry
says: a post is an intake, admitted only by the receiving system's operator. `content-rules` names the self-imposed
rules a subscriber reads before posting, rendered in the repository's root `CONTENT-RULES.md`: layer 1 and this
channel's own rule. `visibility: private` admits binary attachments and personal data, and holds only while the
hosting does not say the repository is public (J1). Nothing moderates a post; changing the rules takes a new entry by the creator (L7).>
