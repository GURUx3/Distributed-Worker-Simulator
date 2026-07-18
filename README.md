# Distributed Worker Simulator

A small Go project built to learn concurrency and distributed systems from scratch.

## What this is

A manager assigns fake jobs to a set of workers. Workers pick up jobs, process them, and return results. The project starts as a single program using goroutines and channels, then grows into separate processes communicating over the network.

## Why this exists

This is a personal learning project, not a production tool. The goal is to understand, through building rather than reading, how concurrency and distributed job processing actually work in practice.

## Stages

1. Single program, one manager, multiple worker goroutines, communication through channels.
2. Manager and workers split into separate processes, communicating over TCP or HTTP.
3. Basic failure handling, such as timeouts and worker restarts.

## Status

Work in progress. Built as part of a weekend learning exercise.

## What I'm learning

- Goroutines and channels
- Worker pools
- Basic networking with the net package
- Fundamentals of distributed systems, such as coordination and failure handling


-   [Gurux3](https://www.github/Gurux3.com)

## License

MIT