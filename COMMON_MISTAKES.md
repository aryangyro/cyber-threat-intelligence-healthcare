# Common mistakes in cyber threat intelligence

Mistakes teams make when they start doing threat intelligence — most of them come from treating CTI like a feed to consume instead of a process to run. Each one below is a mistake this case study either shows or warns against, with what to do instead.

---

## 1. Treating a pile of indicators as intelligence

**The mistake:** collecting thousands of IPs, domains, and hashes, blocking them all, and calling that threat intelligence.

**Why it hurts:** an indicator on its own answers no question. It does not say who is attacking you, why, what they want, or what to do next. Worse, indicators go stale fast — an attacker changes an IP in minutes. A team that measures itself by how many indicators it collected has a big list and no understanding.

**Do this instead:** start from a question — the report calls these Priority Intelligence Requirements. "Are we in the early stages of a ransomware attack?" is a question; "give me all the bad IPs" is not. Collect indicators to answer a question, and judge the work by whether the question got answered.

## 2. Blocking one indicator and calling the attack over

**The mistake:** the SOC blocks `185.220.101.1`, closes the ticket, and everyone relaxes.

**Why it hurts:** the attacker still has stolen passwords, still has a foothold on the network, and will be back from a different address within the hour. In this case study, blocking the IP does nothing about the phished credentials, the lateral movement, or the PowerShell activity. One indicator is one door; the attacker has the keys to the building.

**Do this instead:** treat an indicator as a starting point for hunting, not as the finish line. Search the logs for the same behaviour — logins at odd hours, unusual PowerShell use — and work through the whole chain in the scenario before closing anything.

## 3. Collecting everything because you have no priorities

**The mistake:** subscribing to every free threat feed, ingesting every report, and drowning in data with no idea what matters to *your* organisation.

**Why it hurts:** this is how alert fatigue happens. A healthcare provider does not need intelligence about attacks on banks or power grids — it needs intelligence about ransomware groups that target hospitals, phishing aimed at clinical staff, and stolen health-record credentials for sale. Without priorities, the important signal hides in the noise, exactly like it did in this case.

**Do this instead:** write down three to five questions your organisation actually needs answered, and collect only what helps answer them. Everything else is noise you are paying to store.

## 4. Trusting a feed without checking it

**The mistake:** importing an indicator list and blocking everything on it, no questions asked.

**Why it hurts:** feeds contain mistakes — an IP that used to be malicious and now belongs to a legitimate clinic, a domain flagged because it *looks* similar to a bad one, a hash from a report about a different attack. Blocking a legitimate service disrupts care, and a team that has cried wolf a few times stops trusting its own blocks.

**Do this instead:** check an indicator against your own logs before you block it. Did anyone here actually connect to it? Does the context fit? One quick check turns a guess into evidence, and it is the difference between information and intelligence.

## 5. Ignoring confidence — treating every report as equally certain

**The mistake:** "A report says this group targets hospitals" is treated as fact, with no note of how sure anyone is or where the claim came from.

**Why it hurts:** intelligence comes with uncertainty, and decisions made on shaky intelligence are shaky decisions. If the source is a single anonymous post, that is very different from three independent reports plus your own logs. When confidence is never recorded, nobody can tell which conclusions are solid and which are guesses — so all of them get treated the same.

**Do this instead:** note the source and your confidence every time you write a judgement down. "High confidence, confirmed in our own logs" and "low confidence, single unconfirmed source" should lead to very different actions.

## 6. Naming the attacker too early

**The mistake:** after the first phishing email, someone declares "it is group X" and the whole response is built around that guess.

**Why it hurts:** early attribution is usually wrong, and it narrows the team's thinking. If you decide it is a known ransomware group, you look for their known tools and miss the different tools actually being used. The report deliberately names no threat actor for this reason — the behaviours (phishing, stolen logins, lateral movement, encryption) matter more than the name, because the response to the behaviour is the same either way.

**Do this instead:** describe what is happening and what to do about it first. Attribution can come later, when there is real evidence — and often it does not change the response at all.

## 7. Keeping intelligence in one person's head

**The mistake:** one analyst understands the attack, writes nothing down, and goes on holiday. The rest of the team is back to staring at unrelated alerts.

**Why it hurts:** threat intelligence only helps if the people who need it can find it. In this case study, the pieces of the attack were each visible to a different person in a different tool — the failure was not missing data, it was that nobody put it together and shared the picture. An insight that is never written down and shared does not exist for the team.

**Do this instead:** write short, plain notes as you go — what you saw, what you think it means, what should happen next — and keep them where the whole team can read them. That is what the report in this repo is for, and it is why a shared platform (a TIP) beats a spreadsheet on one person's laptop.
