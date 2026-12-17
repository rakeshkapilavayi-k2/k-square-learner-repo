# Day 3 field report: ClaimDesk's server, built from code

## 1. Summary for Ramesh

Yes, the server, its firewall rule (the "door") and a document bucket (file storage) can be rebuilt from code. I built all three again from a fresh copy of the code plus my `storage.tf` file, and the app opened.
It was not an identical copy: the server address and bucket name changed, and claim data is not restored by the code.
The door is set to allow web access only from the address in the settings file, not the whole internet.
After I closed my test opening and after the rebuild, `terraform plan` (a preview of differences) showed no changes.

## 2. What I did

### Job A: a home for claim documents

- **My plan line:** `Plan: 1 to add, 0 to change, 0 to destroy.`
- **Why it matters to Meridian:** claim documents get a private place that is separate from the server. This lab did not connect the app to it.

### Job B: somebody left the door open

- **What `terraform plan` showed me:** a `-` in front of `0.0.0.0/0` (anyone on the internet) and `Plan: 0 to add, 1 to change, 0 to destroy.` This difference between the code and the real setup is called drift.
- **What I would ask before closing the door at a real client:** Who opened it, why, and is anyone relying on it right now? I would explain the security risk and agree the change quickly.

### Job C: the handover test

- **How long the rebuild took:** about five minutes from starting `terraform apply` to ClaimDesk answering on the new address.
- **What came back, and what did not:** the server, door and bucket came back. `GET /claims` returned an empty list (`[]`), so no earlier claim data was there.

## 3. One risk I see

The database runs on the server itself. In Job D, changing `dev` to `demo` produced `Plan: 1 to add, 0 to change, 1 to destroy.`, which means the server would be replaced and its claims lost. I did not apply it. This is a high risk. Before any such change, I would check that a recent backup exists and can be restored.

## 4. How I used AI

- **The most useful question I asked, and what I learned:** I asked which IP address I needed. I learned that `ipconfig` shows my laptop's local addresses, while the door needs my public address, the one websites see.
- **One thing the AI told me that I checked in my own terminal:** the AI said changing `app_env` would replace the server. My `terraform plan` showed "must be replaced", which confirmed it.

## 5. One problem I hit

After the rebuild, the app page timed out in Chrome on my laptop while I was using a phone hotspot. A later attempt in Edge loaded the page. I did not confirm the exact cause. I learned to check the public IP address, the door rule and whether the server has finished starting.
