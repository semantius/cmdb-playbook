---
name: cmdb-playbook
description: >-
  Build a free Configuration Management Database (CMDB) module on Semantius.
  Use for requests to build a CMDB, configuration item, service mapping or IT
  infrastructure inventory system, in any wording. Typical entities:
  Configuration Item, Configuration Item Type, Department, Location, Support
  Team, Configuration Item Relationship, Relationship Type, Discovered Item,
  Discovery Source, Import Run, CI Attribute, CI Attribute Value, Linked
  Ticket, Affected Configuration Item, Change Request, Software Installation,
  Software Product, Vendor, Product Model, Contract, Contract Coverage.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
---

# CMDB Playbook

Build a Configuration Management Database (CMDB) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core feature is always included. Common features are included
in the common setup. Also available features are included only when the user
chooses them in the questionnaire. Every entity and enum belongs to every
feature that needs it and is built once, when at least one of its features
is included, adjusted only by naming rules and by deduplication against the
user's instance.

**Core:**

- Configuration item register. Entities: Configuration Item, Configuration
  Item Type, Department, Location, Support Team. Enums: CI Status,
  Criticality, Data Classification, Environment.

**Common:**

- Dependency mapping. Entities: Configuration Item Relationship,
  Relationship Type.
- Import from discovery tools. Entities: Discovered Item, Discovery Source,
  Import Run.
- Own details for each class. Entities: CI Attribute, CI Attribute Value,
  Configuration Item Type.
- Tickets linked to configuration items. Entities: Linked Ticket.
- Change requests. Entities: Affected Configuration Item, Change Request,
  Support Team. Enums: Change Type.
- Installed software. Entities: Software Installation, Software Product,
  Vendor.
- Product model catalog. Entities: Product Model, Vendor.
- Support contracts and warranties. Entities: Contract, Contract Coverage,
  Vendor. Enums: Contract Type.

**Also available:**

- Change approvals. Entities: Change Approval, Affected Configuration Item,
  Change Request. Enums: Change Type.
- Business services. Entities: Business Service, Service Component,
  Department, Support Team.
- Configuration item groups. Entities: Configuration Item Group.
- Several responsible people per item. Entities: Configuration Item
  Responsibility, Employee, Support Team. Enums: Responsibility Role.
- Configuration audits. Entities: Audit Finding, Configuration Audit.
- IP addresses and networks. Entities: IP Address, IP Network.
- Certificate tracking. Entities: Certificate, Certificate Installation.
- Equipment movement history. Entities: Equipment Movement, Department,
  Employee, Location.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Software licenses. Entities: License Assignment, Software Installation,
  Software License, Software Product, Vendor.
- Tags on items. Entities: Tag.
- Cloud accounts. Entities: Cloud Account.
- Disposal records. Entities: Disposal Record.
- Change advisory board. Entities: Affected Configuration Item, Board
  Member, Change Advisory Board, Change Approval, Change Request.
- Change templates. Entities: Affected Configuration Item, Change Request,
  Change Template.
- Internet and telecom circuits. Entities: Circuit, Vendor.
- Compliance scope. Entities: Compliance Framework, In-Scope Item.
- Item matching rules. Entities: Configuration Item Type, Discovered Item,
  Discovery Source, Matching Rule.
- Maintenance windows. Entities: Maintenance Window, Maintenance Window
  Item.
- Rack layout. Entities: Location, Rack, Rack Placement.
- Sensitive data on systems. Entities: Data Category.
- VLAN records. Entities: IP Network, VLAN.
- Allowed relationship rules. Entities: Configuration Item Relationship,
  Configuration Item Type, Relationship Rule, Relationship Type.
- Component parts. Entities: Component Part.
- Configuration baselines. Entities: Baseline Item, Configuration
  Baseline.
- Data quality rules. Entities: Configuration Item Type, Data Quality
  Rule.
- DNS records. Entities: DNS Record, DNS Zone.
- Ports and cabling. Entities: Cable, Network Port.
- Source priority rules. Entities: Configuration Item Type, Discovered
  Item, Discovery Source, Source Priority Rule.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- IT service desk (Department, Employee, Linked Ticket, Location, Product
  Model, Support Team)
- IT asset management (Department, Employee, Location, Product Model,
  Software Product, Support Team, Vendor)
- Network discovery (Support Team)
- Vulnerability management (Compliance Framework, Software Product,
  Support Team)
- Business continuity planning
- Software release management
- Password management
- Monitoring (Linked Ticket, Support Team)

Similar products: Device42, Freshservice, Jira Service Management,
ManageEngine ServiceDesk Plus, SolarWinds Service Desk, HaloITSM, iTop.

**Notes (modeling facts the build applies):**

- Configuration Item records its function and use (payment card standard).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `cmdb` ("Configuration Management Database") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Software licenses, Tags on items, Cloud accounts, Disposal records,
   Change advisory board and 15 more. Just ask if you want to see the full
   list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core feature and the common features (Dependency mapping, Import from
   discovery tools, Own details for each class, Tickets linked to
   configuration items, Change requests, Installed software, Product model
   catalog, Support contracts and warranties), and apply any feature choices
   already named in the request. Also available features (Change approvals,
   Business services, Configuration item groups, Several responsible people
   per item, Configuration audits, IP addresses and networks, Certificate
   tracking, Equipment movement history) are included only when the request
   or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core feature is always included and is not listed. List
   the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Configuration Management Database" with slug `cmdb`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
