# DARTT Symbol Extractor

This is a standalone module implementing the functionality originally produced in the dartt dashboard software.

It is designed to be ported into new projects arbitrarily. For example, a command line tool which takes a .elf and base symbol as an argument to do CLI based live expressions/interaction.

It can be useful for other dashboards too - for example a SDL2 video renderer for a robot car with different peripheral control interfaces could render
flexibly/dynamically based on the firmware without programmer intervention on changes.

## DARTT Dashboard

This code currently owns the functionality of DWARF symbol tree extraction as non-portable internal functionality. The objective of this project is to extract that functionality into a standalone project with a linkable library core. This core will then be used 

Once this project is built and linkable, the dashboard should link it as a submodule and the submoduled dependencies (elfio, json, libdwarf, and dartt-protocol) can be removed from the dashboard parent.

## Library Core

At its core the library should create dartt symbol trees, and contain core utilites for working with them. For example, finding elements by property via iterative depth or breadth first search (find by name, find by offset, etc). 

The core utilities from the dashboard software are in ui.cpp/ui.h and elf_parser.cpp/elf_parser.h - but tree creation, traversal, elf parsing and elf content json generation should all be extracted to this core standalone module. 

## Gtest

This project should include Gtest C++ unit testing. I don't currently know how to set up that boilerplate - we'll start with a couple of simple tests (DFS of an example symbol tree with node order confirmation) and build from there. 
