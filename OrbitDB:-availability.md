## Where does data added to IPFS go?

The data added to IPFS locally (in your own computer) will get garbage collected as well as data available on different peers if they aren't "used" often. So to avoid getting garbage collected, we have to "pin" content. As long as the data is pinned – or found available in other peers in general – it'll always be available. Permanent != persistent.

## OK, so Orbit does that for me and I don't have to deal with that, right?

Sadly, wrong. Orbit is a CRDT / database / protocol layer on top of IPFS but it doesn't handle content pinning so far. So we'll have to pin it ourselves (i.e users) or use a pinning service. One of the things that orbit needs to improve is to be more user-friendly when it comes to getting the right hash to pin. So we can make sure the data will always be there.

## Permanent vs persistent

Sometimes I got confused by the word "permanent" and ask myself if the data/object is permanent, how can it be ephemeral as well? The thing here is that it's all about the "link", content addressing is permanent but hosting content must not be permanent :)

**References:**
- https://github.com/ipfs/faq/issues/47

(Taken from https://github.com/JoinColony/orbit-poc/issues/47)