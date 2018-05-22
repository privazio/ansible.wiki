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

Ansible includes already many other well established cloud modules. Our design decisions should also be influenced by the patterns we observe in these modules. 

## C. Part of a Family

We must not only fit Ansible, but also integrate in the OpenNebula family. 

When deciding over nomenclature and assigning responsibilities to modules we must rely in how the "OpenNebula family" already works. 

A good starting point is to mimic the OpenNebula XMLRPC api. If possible: use the same modules, assign them the same responsibilities and use the same nomenclature for method. See D for when and how to break this.

## D. Transfer of Responsibility

When trying to allocate responsibilities into different modules, while being coherent with OpenNebula API, sometimes we find a fundamental problem:

* OpenNebula XMLRPC API can be considered "Imperative" or based on "instructions".
* Ansible is a Configuration Management system that takes a "Declarative" definition of the desired final state.

Ansible generally works by first checking if the system is in the desired state, and only if it is not, actions are performed.

For example, one would say:

* OpenNebula: Dear Markeplace Application, export yourself and tell me the resulting Template ID. (an Order)
* Ansible: I desire a Template called Linux that must be exported from Marketplace Application ID X. (the result)

In the Ansible case the Object we are manipulating is the Resulting from the operation, while in the case of OpenNebula the action export is used from the object that "triggers" the action.

In such cases it makes sense to "transfer" the responsibility from one to the other. In this example the module could be:
```
one_template:
  name: MyTemplate
  exported_from: MarketAppID
```
This makes sense because the "subject" of the desired state is the template. We don't really care of the state of the Market Application, we care bout it only if our template is not present as an intermediate step to reach the desired state.

This became easier to understand when we consider for example:

```
one_template:
  name: MyTemplate
  user: john
  group: developers
  exported_from: MarketAppID
```

In general transferring responsibilities when writing ansible modules is justified if we need to observe the principle of desired state. The key question to answer in order to decide if a responsibility needs to be transferred is: Who is the subject of the desired state?

## E. Loose Interfaces

OpenNebula uses a "templating" system. Most API calls take a set of minimal parameters and a template. By making the "fixed" parameters minimal and using a fairly generic "template", maintainability improves considerably (at the expense of the quality of the interfaces).

Ansible modules must also take advantage of this construct and take a "template" parameter when pertinent. This will make modules more maintainable.

### E.1 The right balance 

Generally speaking Ansible modules tend to use specific parameters for each possible option. A key side benefit of specific parameters is that they get documented properly. 

However there are already modules using inline templating too such as docker_service that can inline a docker_compose definition as parameter. The ansible module references docker_compose as the source of documentation.

It is understandable that docker_service uses inline templating due to the complexity of the data structure and the probability of upcoming changes. OpenNebula fits well this category too.

The question is achieving the right balance between a modules where everything is specified in the template, forcing ansible users to know the inners of the templates, and modules were all possible configurations are handled in specific parameters, which will result in very difficult to maintain code, let alone module compatibility with multiple OpenNebula platform versions.

As a guideline we can rely on decisions made by OpenNebula itself. By looking at Sunstone UI, Templates are considered "advanced",  while UI controls have been created for some specific options, which are those most frequently used.

As a starting point ansible modules should take an inline template (considered advanced) and provide arguments for those options that have their own UI controls in Sunstone.

Our ultimate goal should be to limit parametrization to that 20% of options that make 80% of the use cases, and leave the rest to inline templates.
