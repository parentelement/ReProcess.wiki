# Background
ReProcess is a simple, lightweight, asynchronous wrapper around a standard Process.  The purpose of this library is to allow processes to be started and run in the background, enabling the async processing of StdErr and StdOut messages.  I developed it to facilitate the building and running of custom docker images that I use with .NET Aspire projects.

# Supported Platforms
The initial push is written in .NET 8 and tested only on Windows.  As it's developed, I may back down the version to expand compatibility and will be testing on Linux and OSx as well.
