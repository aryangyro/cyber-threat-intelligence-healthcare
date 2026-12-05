# Troubleshooting — when threat intelligence work goes wrong

This is the "something is off, what do I check first?" companion to
the README and the report. Each problem below shows up in real CTI
work, especially in healthcare, with the first checks that actually
help — and the mistake people usually make instead.

## 1. "We have thousands of alerts and no idea which matter"

**Symptoms:** the team is drowning in alerts, most of them harmless,
and the real attack is hiding in the noise.

**Check first:**
- Is there a question the intelligence is supposed to answer? Without
  a question — "are we in the early stages of ransomware?" — every
  alert looks equally important.
- Are the indicators scored, or just collected? An indicator with no
  confidence rating and no expiry date is a fact with no judgement
  attached.
- Are you re-checking indicators that are months old? A domain that
  was malicious in January may be harmless now, or owned by someone
  else entirely.

**Common mistake:** collecting more indicators. More data does not fix
a triage problem — a scoring rule and an expiry date do.

## 2. "The indicator was right, but we still got hit"

**Symptoms:** the malicious IP or domain was in the feed, it was even
blocked, and the attack still succeeded.

**Check first:**
- Was it blocked everywhere, or only on one tool? An IP blocked at
  the firewall but allowed through the VPN is not really blocked.
- Did the attacker change indicators? A blocked domain is cheap for
  an attacker to replace. If the block was the only defence, the
  attacker just registers a new one.
- Was the indicator acted on in time? A feed that updates once a day
  is too slow for an attack that moves in an hour.

**Common mistake:** treating a blocked indicator as a solved problem.
Blocking is a speed bump, not a fix — the underlying access (the
phished account, the unpatched server) is still there.

## 3. "Two feeds disagree about the same indicator"

**Symptoms:** one feed says an IP is malicious, another says it is a
legitimate hospital supplier, and the team cannot decide.

**Check first:**
- How old is each report? An IP address changes hands. A report from
  six months ago may describe a different owner entirely.
- What is the evidence behind each claim? A feed that cites a malware
  sample is stronger than one that cites "suspicious behaviour" with
  no detail.
- Is it a shared address? A cloud IP or a shared hosting address can
  host a hospital portal and a malicious site at the same time.

**Common mistake:** blocking the indicator to be safe and breaking a
real service. In a hospital, blocking a supplier's IP can stop
prescriptions or lab results — the cost of a false positive is real.

## 4. "The report is finished, but nobody reads it"

**Symptoms:** a careful intelligence report exists, and the people who
need it never act on it.

**Check first:**
- Does it answer a question the reader actually asked? A report that
  describes the threat in general, without saying what to do about
  it, gets filed and forgotten.
- Is the recommendation specific enough to act on? "Improve
  monitoring" is not an action. "Block these three domains at the
  firewall today" is.
- Was it written for the right audience? A technical report sent to a
  hospital manager, or a one-page summary sent to the engineers who
  need the details, both miss.

**Common mistake:** making the report longer. A report that is not
read is not fixed by more pages — it is fixed by a clearer question
and a concrete recommendation on the first page.

## 5. "We cannot tell whether the incident is over"

**Symptoms:** the ransomware is contained, but nobody can say with
confidence that the attacker is fully out.

**Check first:**
- Are you looking for persistence, not just the original malware? A
  scheduled task, a new admin account, or a changed service can
  bring the attacker back after the malware is removed.
- Have the compromised credentials been reset — all of them? Resetting
  the one phished account while leaving the service accounts it
  touched is leaving the door open.
- Is monitoring still watching the same indicators? If the team stops
  watching once the incident is "closed", a quiet return goes
  unnoticed.

**Common mistake:** declaring the incident over when the symptoms
stop. The incident is over when the attacker has no way back in,
and that has been checked — not when the alarms go quiet.

## A short checklist to keep

- [ ] Every indicator has a confidence rating and an expiry date.
- [ ] Blocks are checked on every path in, not just one tool.
- [ ] A report starts with the question and the action, not the background.
- [ ] Compromised credentials are all reset, including service accounts.
- [ ] "Incident closed" means persistence was checked, not just symptoms.
