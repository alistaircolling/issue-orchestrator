# Architecting a system to complete issues in github and raise PRs autonomously 

## Overview
 We're researching and planning a system using multiple AI agents that will complete GitHub issues on a repository and create high quality PRs.

## Main parts of the system

### Task creation

The user creates github issues for tasks that need to be completed after manual testing.

###  Completing the tasks
An agent or multiple agents work through github issues, before submitting a pr the agents should run the pr-review skill themselves or something similar to ensure their work is of high quality. I would like to use codex using Pi harness to do to do the actual coding 

### Testing 
If we can set up E2E testing this would be nice so an agent can write e2e tests then they can be run in the ci on a browser using the feature, e.g. logging in, changing a setting, adding a new bookine etc. We could add this later once the task orchestration system is set up to create the PRs. Ideally we don't want ai to do the testing as it burns a lot of tokens. The approach would be to get an agent to write really good test, e2e if possible that then run in the CI e.g. using playwright or another tool if you can find better alternatives https://playwright.dev/docs/intro


## Key metrics
The 2 important metrics are:

1. code quality: the feature / bug works as defined in the github issue, consistency with existing patterns, ensure code is DRY and not duplicating logic

2. cost: using the correct model and being economical with token costs / usage. i have a claude code Pro subscription and a codex plus subscription so there are limits on usage. the idea for this system is that the system can be set running on a list of issues and work through them then once tokens run out the system can pause and continue when the next time limit window starts. ideally we wont hit the limit though our
goal is to be as economical as possible without compromising on the code quality delivered.
https://pi.dev/packages/pi-subagents

3. keep it simple: ease of setup / configuration / maintenance / extensibility (once we get the basics working)

## Notes
- review pi.dev and also available packages that are popular and may be useful
- search online to see if this kind of system has been set up before and if there are existing tools we can easily use. weigh this against the benefits / ease of setting up our own system. what were other people's findings when trying to set this up?
- our aim is to make a system that creates very good code without burning millions of tokens.
- can /loop or /goal or other claude / claude code tools help us? https://code.claude.com/docs/en/overview
- are there packages for pi that can help us? 
- what about hermes agent could this help for this task ? https://github.com/nousresearch/hermes-agent
- should we consider running agents on a vps so that they can run when i am not at my laptop? can we use codex cloud for this with my codex plus subscription? 
- if there is some part of our requirements or architecture for this system that can be improved, please sugget the improvement. 
- there is a specific repo i want to use this system in initially, consider where the infra / code for this system lives, in that repo? config elsewhere?
- can we use one agent as an orchestrator? is this a good approach? or do we have multiple agents (or a single one) running on a loop

## Tools
- use the twitter cli tool to search for the latest and most popular approaches over the last 6 months: `twitter --help` shows the options. example usage: `twitter search "pi agent subagent"`
- consider who plausible and reliable tweets are (e.g. they seem legit, not clickbait). score 1<100. score must be over 70 for the tweet to be considered valid
- from twitter results review the related articles linked from tweets where thy exist
- do web searches as well as research
- search on github, maybe there are trending repos that can help us. review top starred repos for the last 6 months etc.
- if you want to use additional tools ask permission



## Next steps
1. Write requirements doc
Ask me questions if anything isn't clear on our aims. /grill-me so we can check that our goals are clear. once we have a shared understanding create a document with the requirements for this system. requirements.md

2. Research existing options / approaches
Then, once we have the requirements doc, research online, review options that are already available to us if they exist and the pros / cons / ease of set up. consider different approaches for a custom system we build. Can we combine multiple approaches? how can we keep the system as minimal as possible with minimal setup. This outputs a document as well. keep the document concise, give a brief overview for the different sections, then primarily use bullet points < 8 words and provide links to articles / tools /  items referenced. 

3. We decide on an approach and write the plan implementation.md

4. We implement the plan

