<img align="left" src="https://github.com/BobbyCannon/Cornerstone/blob/master/Cornerstone.png?raw=true"
    height="64" width="64" style="margin-bottom: 8px; margin-right: 8px;" />

# Cornerstone

This repository is the **v3** line. It stays MIT. See [license.txt](license.txt).

The Presentation stack in this tree stops here. The rest of the framework is being rewritten as **vNext**. Reliability comes before speed, and speed comes before features. A change that hurts reliability does not ship. A feature that hurts speed does not ship.

When vNext launches, this repository is replaced. History and the current tree go away. Existing clones and forks will not fast-forward.

I am rewriting Cornerstone, my cross-platform .NET UI framework, as Cornerstone.vNext, and Grok Build is the developer and I'm the architect. The framework runs applications on Windows, Linux, macOS, Android, iOS, and the browser. A developer writes the application, the view models, and the views in C# and .cxaml. The framework creates the views, lays them out, themes them, handles input, and presents the picture. Grok works from contracts checked into the tree: AGENTS.md, .grok/rules, and session memory. Those rules require it to name the behavior before editing, fix the cause, keep the change true for every view, leave a platform host alone unless the design changed, and update the matching doc in the same edit. I direct the work and I test it. A guess gets rolled back. That is how a production UI framework gets built with Grok. The model writes the implementation, and the repository holds the engineering bar.

Changelog: [changelog.md](changelog.md). Docs: [Cornerstone.Documentation/Readme.md](Cornerstone.Documentation/Readme.md).

`Cornerstone.Presentation` includes source from the other projects. The upstream license and the other third-party notices are in [Cornerstone.Presentation/NOTICE.md](Cornerstone.Presentation/NOTICE.md).
