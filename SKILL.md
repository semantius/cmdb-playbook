---
name: cmdb-playbook
description: >-
  Build a free Configuration Management Database (CMDB) module on Semantius.
  Use for requests to build a CMDB, configuration item, service mapping or IT
  infrastructure inventory system, in any wording. Typical entities:
  Configuration Item Types, Configuration Items, Departments, Locations,
  Support Teams, Configuration Item Relationships, Relationship Types, Service
  Components, Services, Software Installations, Software Products, Vendors,
  Product Models, Contracts, Covered Items, Changes, Changed Items.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
---

# CMDB Playbook

Build a Configuration Management Database (CMDB) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Configuration item register. Entities: Configuration Item Types,
  Configuration Items, Departments, Locations, Support Teams. Enums: Business
  Criticality, Data Classification, Environment.
- Dependency mapping. Entities: Configuration Item Relationships,
  Relationship Types.

**Common:**

- Service mapping. Entities: Service Components, Services, Departments,
  Support Teams. Enums: Business Criticality.
- Software inventory. Entities: Software Installations, Software Products,
  Vendors.
- Product model catalog. Entities: Product Models, Vendors.
- Support contracts. Entities: Contracts, Covered Items, Vendors. Enums:
  Contract Type.
- Change records. Entities: Changes, Changed Items. Enums: Change Risk,
  Change Type.

**Also available:**

- Discovery review. Entities: Discovered Items, Discovery Sources.
- Configuration audits. Entities: Audit Items, Configuration Audits.
- Equipment assignments. Entities: Equipment Assignments, Employees,
  Locations.
- Software licenses. Entities: Software Licenses, Software Installations,
  Software Products, Vendors. Enums: License Type.
- IP address management. Entities: IP Addresses, Subnets, VLANs.
- Certificate tracking. Entities: Certificate Installations, Certificates.
- Equipment disposals. Entities: Equipment Disposals, Vendors. Enums:
  Disposal Method.
- Responsibility assignments. Entities: Responsibility Assignments,
  Employees. Enums: Responsibility Role.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Change approvals. Entities: Change Approvals, Changes.
- Cloud account tracking. Entities: Cloud Accounts, Vendors.
- Incident history. Entities: Incident Configuration Items, Incidents.
- Compliance scope tracking. Entities: Compliance Assignments, Compliance
  Frameworks.
- Rack layout. Entities: Locations, Rack Positions, Racks.
- Configuration item groups. Entities: Configuration Item Groups, Item
  Group Members.
- Domain names. Entities: Domain Names, Vendors.
- Lifecycle events. Entities: Lifecycle Event Types, Lifecycle Events.
- Maintenance windows. Entities: Maintenance Window Items, Maintenance
  Windows.
- Outage history. Entities: Affected Items, Outages, Services.
- Sensitive data mapping. Entities: Data Categories, Data Holdings.
- Configuration baselines. Entities: Baseline Items, Configuration
  Baselines.
- Circuit tracking. Entities: Circuits, Locations, Vendors.
- Configuration standards. Entities: Configuration Item Types,
  Configuration Standards, Required Settings.
- Cable and port tracking. Entities: Cables, Network Ports.
- Change advisory boards. Entities: Board Members, Change Advisory Boards,
  Change Approvals, Changes.
- Spare parts and consumables. Entities: Locations, Stock Items.
- Data quality rules. Entities: Configuration Item Types, Data Quality
  Rules.
- DNS records. Entities: DNS Records, DNS Zones.
- Hardware components. Entities: Hardware Components.
- Power supply mapping. Entities: Power Connections, Power Sources.
- Relationship rules. Entities: Configuration Item Types, Relationship
  Rules, Relationship Types.
- Source precedence rules. Entities: Configuration Item Types, Discovery
  Sources, Source Precedence Rules.
- Approved deviations. Entities: Approved Deviations, Configuration
  Standards, Required Settings.
- License assignments. Entities: Employees, License Assignments, Software
  Licenses, Software Products.
- Service dependencies. Entities: Service Dependencies, Services.
- Standard checks. Entities: Configuration Standards, Standard Checks.
- Support team members. Entities: Support Team Members, Support Teams.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- IT service desk (Changes, Departments, Employees, Incidents, Locations,
  Support Teams)
- IT asset management (Departments, Locations, Support Teams, Vendors)
- Infrastructure monitoring (Incidents, Support Teams)
- Vulnerability management
- Business continuity planning
- Password and secrets management
- Change management (Changes, Incidents, Support Teams)

Similar products: Device42, Freshservice, Jira Service Management,
ManageEngine ServiceDesk Plus, SolarWinds Service Desk, iTop.

**Notes (modeling facts the build applies):**

- Configuration Item records its recovery time objective and the date its
  entry was last checked (New York financial services cybersecurity
  regulation).
- Configuration Item records the firmware version (CMMC).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Network discovery (Configuration Items, Discovered Items, Software
  Installations): Scan the network on a schedule and take in the devices and
  software it finds.
- Service desk link (Configuration Items, Services): Share items with the
  ticket system so that tickets and changes can point to them.
- Cloud resource import (Configuration Items): Take in virtual machines,
  databases and other resources from cloud accounts such as AWS and Azure.
- Device management sync (Configuration Items, Software Installations):
  Take in laptops, phones and their installed software from a device
  management tool such as Microsoft Intune or Jamf.
- Employee directory sync (Departments): Take in people and departments
  from a directory such as Microsoft Entra ID.
- Visual dependency map (Configuration Item Relationships, Configuration
  Items): Draw items and their connections as a map that can be followed
  step by step.
- Installed software collection (Software Installations, Software
  Products): Read the software installed on each computer through an agent
  or a scan.
- Warranty lookup (Configuration Items, Contracts): Fetch warranty end
  dates from the manufacturer by serial number.
- Virtualization sync (Configuration Item Relationships, Configuration
  Items): Take in virtual machines and their hosts from platforms such as
  VMware vSphere.
- Label printing and scanning (Audit Items, Configuration Items): Print
  labels for equipment and scan them with a phone during a check.
- Monitoring link (Configuration Items, Outages): Match alarms from
  monitoring tools to the item they come from.
- End-of-support lookup (Product Models, Software Products): Get the dates
  when the manufacturer stops supporting a product from an online catalog.
- Automatic dependency discovery (Configuration Item Relationships,
  Configuration Items): Watch network connections between systems and
  suggest or create the dependencies between them.
- Certificate scan (Certificate Installations, Certificates): Read
  certificates from servers on a schedule and update their expiration dates.
- Monitoring tool import (Configuration Item Relationships, Configuration
  Items): Read devices and their connections from a monitoring tool.
- Online application discovery (Software Products): Find the online
  applications people use by reading sign-ins or connected accounts.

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
   Change approvals, Cloud account tracking, Incident history, Compliance
   scope tracking, Rack layout and 23 more. Just ask if you want to see the
   full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Service mapping, Software
   inventory, Product model catalog, Support contracts, Change records), and
   apply any feature choices already named in the request. Also available
   features (Discovery review, Configuration audits, Equipment assignments,
   Software licenses, IP address management, Certificate tracking, Equipment
   disposals, Responsibility assignments) are included only when the request
   or questionnaire chooses them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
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

   Before that response, write `cmdb-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
