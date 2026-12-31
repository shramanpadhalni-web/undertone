# Risks

What I would tell a customer before the first pilot, sorted by how much they matter.

**1. Nothing here has met a real plant.** The simulator and the detection share their physics. Every number says how well the method works against my own idea of a plant.

**2. How fast a plant ages is my estimate.** If a real one ages faster, there will be false alarms. I would set these limits from the maintenance records of the first plant, before any alarm goes to a person.

**3. The first two hours have to be healthy.** What is broken then becomes normal.

**4. The keys of all sites are one setting.** Clouds limit how large it may be. That is enough for about 1,500 sites on AWS and Google Cloud, and about 600 on Azure. A new key needs a restart, but no gap. The next step is a table of keys, or certificates.

**5. One connection to the database.** Uploads and the page wait in the same line. If the database is farther away than in my test, each upload takes longer. The next step is a small pool.

| Smaller ones | What happens | What would help |
|---|---|---|
| A gateway is alone | if it dies, nobody watches that plant. The hub notices the silence | a second one on standby |
| One system of the plant is silent | the whole detection waits for it | judge each value with what is there |
| A site that never sent anything | is only seen on the page | report it |
| The message format has no version | an old hub puts a new kind of message aside | a version field, before the first change |

## What breaks first

| | Today | 10 times | 100 times |
|---|---|---|---|
| Sites | the rate of 1,000 fits easily | 10,000: the keys don't fit into one setting, and a pool of connections is needed | several hubs, each for a region |
| People with the page open | 3 | 30: each asks for all sites every two seconds, in the same line as the uploads | answer from memory |
| Stored readings | 400 days | 1,000 sites are 3.5 billion rows in that time: averages for older days | a store made for time series |
