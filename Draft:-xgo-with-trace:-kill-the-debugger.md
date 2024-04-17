# Draft
Table of content:
  - the problem
  - the solution
  - a practical example

Two use cases:
- read code from zero
- debug unit test faster
   it actually make write unit test faster by inspecting actual values of specific interest point, without debugging.

useful when stack trace goes deeper.

However it seems debug unit test faster is not a claim.

# Overview
Xgo has a set of tools to help go developer write unit tests faster and easier.

This blog introduces the trace utility.

# The problem
There are two cases when we are facing new project.

Take the X project for example, when first encounter its code, we have no idea what the whole thing is.

Reading doc and code is a traditional way to get some knowledge of the project. But it takes time to dive deep.

# Here comes the xgo trace
Once we have a basic understanding of it, we can try to .



# A quick glance
(A screen record)


# Live demo
(A live website)

# How it is implemented? 

# A practical example
(Use kubernetes as an example)

A collection of projects that can be used to demonstrate:
- https://github.com/kubernetes/kubernetes
- https://github.com/milvus-io/milvus
- https://github.com/go-gitea/gitea
- https://github.com/pocketbase/pocketbase

# Summary
With xgo trace utility, you can 

Debugger is usually less needed, thus, xgo with trace, the killer of debugger.
