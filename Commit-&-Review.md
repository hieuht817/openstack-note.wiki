# Openstack Contribution

ref: https://wiki.openstack.org/wiki/How_To_Contribute

## Building Cloud
- official doc: deployers, operations professionals
- commend & edit & log bug
- https://wiki.openstack.org/wiki/Documentation/HowTo
- http://lists.openstack.org/pipermail/openstack-operators/

## Communication
Subscribe to our mailing lists
Join us on IRC: You can talk to us directly in #openstack or one of the other channels
Answer and ask questions on Ask OpenStack

## Mentoring
OpenStack University covers the team and activities around the upstream collaboration trainings we hold prior to the OpenStack Summits twice a year. It also includes the efforts around helping to on board new contributors and help them to become part of the community.
https://wiki.openstack.org/wiki/OpenStack_Upstream_Institute

## Developer
- http://lists.openstack.org/pipermail/openstack-dev/
- #openstack-dev
- Team Guide: http://docs.openstack.org/project-team-guide/
- Dev Guide (Infra): http://docs.openstack.org/infra/manual/developers.html
- [Blueprints](https://wiki.openstack.org/wiki/Blueprints) and [Bugs](https://wiki.openstack.org/wiki/Bugs)
- [Gerrit](http://docs.openstack.org/infra/manual/developers.html#development-workflow)
- [Review](http://docs.openstack.org/infra/manual/developers.html#code-review)

1. Bug fixing
- status: [confirmed, triaged](https://bugs.launchpad.net/openstack/+bugs?orderby=-importance&search=Search&field.status:list=CONFIRMED&field.status:list=TRIAGED)
- should contain tips for fixing
- fix: self-assign, "In progress", branch the code, implement, fix, propose
- [low-hanging-fruit](https://bugs.launchpad.net/openstack/+bugs?orderby=-importance&search=Search&field.status:list=NEW&field.status:list=CONFIRMED&field.status:list=TRIAGED&field.tag=low-hanging-fruit)

2. Housekeeping
- always-ongoing efforts:
  - increasing comments
  - pylint
  - code coverage
  - check CI result: [code quality, test coverage](https://wiki.openstack.org/wiki/User_talk:P%C3%A9ter_Heged%C5%B1s)

3. Feature development
- 6 months cycle
- Tracking = [Blueprints](https://wiki.openstack.org/wiki/Blueprints)
  - Design
  - Implementation
- Design Summit (PTG): https://wiki.openstack.org/wiki/Design_Summit
- Propose before **final feature milestone**

4. Reviewing
- [Code Review checklist](http://docs.openstack.org/infra/manual/developers.html#code-review)
- [Nova guidelines](http://docs.openstack.org/developer/nova/code-review.html)
- What community care
- code base

5. CLA

## Tester
1. Testing
2. Triaging bugs
- prioritizing
- confirming

## Doc
- admin doc (openstack-manuals project)
- dev doc (individual project)
- https://docs.openstack.org/doc-contrib-guide/index.html
- https://docs.openstack.org/doc-contrib-guide/quickstart/first-timers.html
- doc bug: https://bugs.launchpad.net/openstack/+bugs?field.tag=documentation
