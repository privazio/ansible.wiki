# OpenNebula Ansible Design Guidelines

_This page is currently a draft for comments_

## Introduction

Our ultimate goal is to create integrate Ansible and OpenNebula in a complete and maintainable way.

The idea behind these guidelines is to help coordinate multiple contributors reducing friction behind design decisions.

## A. Target Use Cases

The OpenNebula Ansible integration targets the following use cases:
1. Full Platform Automation: This is the point of view of the owner of the physical resources. The owner of the OpenNebula installation. For example Hosts, Storage Pools, Users, Groups, VDCs are managed at this level.
2. Full Private-Cloud automation: This is the point of view of the Private Cloud owner. For example Virtual Machines, Virtual Networks, Images are managed at this level
3. Partial Private-Cloud automation: Virtual resources, that may have been created via other tools (sunstone, cli) are managed at this level. 

Each of the previous use cases have different requirements. However, all the use cases are valid and must be observed when taking design decisions. 

To provide some examples: When automating in use case 3, it makes sense to use an inventory script and reference the resources by ID. In the use case 2, IDs are irrelevant, because they are chosen by the platform as resources are created, unique names are more useful. In use case 1 different resources are typically targeted. 

## B. Fitting the Ecosystem

Ansible provides a lot of guidelines for writing modules, plug-ins, etc. We must rely on those when taking our design decisions so that we fit nicely in the ansible ecosystem. These can also be used to decide which design option is better.

## C. Part of a Family

We must not only fit Ansible, but also integrate in the OpenNebula family. 

When deciding over nomenclature and assigning responsibilities to modules we must rely in how the "OpenNebula family" already works. 

A good starting point is to mimic the OpenNebula XMLRPC api. If possible: use the same modules, assign them the same responsibilities and use the same nomenclature for method.

## D. Loose Interfaces

OpenNebula uses a "templating" system. Most API calls take a set of minimal parameters and a template. By making the "fixed" parameters minimal and using a fairly generic "template", maintainability improves considerably (at the expense of the quality of the interfaces).

Ansible modules must also take advantage of this system and take a "template", when pertinent. 


