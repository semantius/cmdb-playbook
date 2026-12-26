# CMDB Playbook

Free Configuration Management Database (CMDB) playbook skill: give it to
Meta Muse, Grok Bot or Claude Code and your agent builds it for you:
Configuration Item, Configuration Item Type, Department, Location, and more.

Keep one trusted record of every server, application, database, and the
connections between them, so changes and incidents can be reasoned about in
minutes. Your agent builds it as a module on
[Semantius](https://www.semantius.com), the agent-first operational
data platform (free tier, or self-host it and keep your data). No
per-seat CMDB license, no vendor lock-in: the
records, rules and permissions are yours.

## What you get

A working Configuration Management Database module. The common setup
includes Configuration item register, Dependency mapping, Import from
discovery tools, Own details for each class, Tickets linked to configuration
items, Change requests, Installed software, Product model catalog, Support
contracts and warranties.

Common setup entities: Configuration Item, Configuration Item Type,
Department, Location, Support Team, Configuration Item Relationship,
Relationship Type, Discovered Item, Discovery Source, Import Run, CI
Attribute, CI Attribute Value, Linked Ticket, Affected Configuration Item,
Change Request, Software Installation, Software Product, Vendor, Product
Model, Contract, Contract Coverage.

Also available in the questionnaire: Change approvals, Business services,
Configuration item groups, Several responsible people per item,
Configuration audits, IP addresses and networks, Certificate tracking,
Equipment movement history.

We recommend a short questionnaire first, so the setup fits your
company. Or your agent can implement the common setup. If a module
like this already exists, it extends it instead of rebuilding.

## Install

Instruct your agent to install the playbook skill. Give this to your
always-on agent (like Meta Muse or Grok Bot), or to one of the
[20+ coding agents](https://www.skills.sh/agent) that support skills
(like Claude Code):

```
Install the playbook skill from github.com/semantius/cmdb-playbook
```

## Then instruct your agent

After installation, instruct your agent to build the module:

```
Build my Configuration Management Database (CMDB) module with Semantius.
```

Your agent checks what already exists on your Semantius instance. We
recommend a short questionnaire first, so the setup fits your company.
Or your agent can implement the common setup. Then it shows the
entity list and builds it. You need a Semantius instance; the free tier is
enough to start.

## License

MIT
