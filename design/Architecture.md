# Overview

Ponte has a small but simple event-driven architecture comprised of the following units:

- An API for handling requests
- A queue to immediately push jobs for deployments in to
- A worker (threaded) which handles the job independently and posts the status to the database
    - the worker is self sustained
    - the worker knows how to create a vm and with what provider to communicate

[[https://github.com/migueltinembart/ponte/wiki/assets/Architecture_overview.svg|alt=architecture]]

## The API

The web-API consists of 2 parts as a whole. One part is the event-driven part where webhooks can interact with the systems for machine to machine based communication. The second part consists of a user facing api which ponte can use to communicate the current job to the user inside github so the user has a single point of contact when addressing deployment statuses in as a pull request status / comment.

## Queue

The queue is a generic queue which gets handled by the [[Storage]] provider itself. As the storage provider can handle pub/sub via Redis, the architecture allows for a real stateless information distribution, meaning that the whole application can be distributed on to multiple containers if needed, while still being a monolithic application in itself.

## Workers

A Worker is basically a separate thread inside the application for handling asynchronous tasks from the queue. The worker will handle units of work by itself, whilst communication with its respective APIs to do its job, while also posting its own status to the storage solution. The worker and the storage provider are coupled by the [[Storage#Implementation]] together, whilst the storage solution should be able to be decoupled when need arises.

## Deployment Plattform

The deployment plattform serves the remote API for our worker to accomplish the single goal of Ponte. By interacting with the API provider, Ponte can create, read, update and destroy a VM. The Provider itself is responsible for creating the VM while Ponte is responsible of providing the right information to the provider API. The deployment Plattform will be abstracted away as a Plugin inside Ponte.

> [!CAUTION]
> More Information should be provided for the Plugin System so users know how to use them.



