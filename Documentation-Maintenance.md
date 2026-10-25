# Documentation Maintenance and Release Publishing

## Intended repository layout

These files are ready to be committed to the **GitHub Wiki repository** associated with `rafageist/ancora-goh` (a separate Git repository, commonly `ancora-goh.wiki.git`). `Home.md` and `_Sidebar.md` are GitHub Wiki conventions. Historical diagrams reside in the `images/` directory.

The primary wiki content should be **English**, while selected historical technical figures remain available in their original form as evidence. See [[Historical-Diagrams]].

## Versioned documentation workflow (planned)

The main software repository should eventually hold **canonical Markdown** that can be synchronized to the wiki via an automated and reviewed process. Releases should generate a PDF from the **exact documentation revision corresponding to the software tag**, rather than from the moving latest wiki head.

**This ZIP does not yet include an implemented CI pipeline or PDF generator.** Those are separately tracked project tasks. Installing this wiki content does not imply the current application has passed tests.

## Maintenance rules

1. Update the source specifications only when the domain semantics or approved design changes; preserve a changelog of differences from the 2010 historical behavior.
2. Separate specification from executable behavior until integration tests establish parity.
3. On each release, record code tag, documentation revision and test/benchmark dataset versions.
4. Treat equations and mathematical claims as controlled artifacts; review notation and examples before changing them.
5. Protect the original thesis and scanned endorsements. Do not publish identifiable information or signatures without review and authorization.
6. Keep related PriorizA research connected but independently versioned.

## Suggested future automated build

A possible pipeline is `versioned Markdown → wiki publication → controlled PDF assembly → attachment to GitHub Release`. Any chosen renderer must support Mermaid diagrams or pre-render their SVG/PNG equivalents, and it must correctly render LaTeX equations (notably in [[PriorizA-in-Timetabling]]). A PDF workflow that omits math or diagrams is not equivalent to the wiki.

## Packaging notes

- `Home.md` is the wiki landing page.
- `_Sidebar.md` is the navigation sidebar; `_Footer.md` is the common footer.
- Each `Title-With-Hyphens.md` file is a standalone wiki page; links use GitHub Wiki's double-bracket links to matching page titles.
- `images/` contains selected technical diagrams extracted unchanged from the source DOCX; these are supplementary historical figures, not polished English replacement diagrams.
- `Historical-Diagrams.md` documents the image mapping and cautions about legacy language.

## Initial review gates

Review the main domain definitions, HRT's direction/non-transitivity, all PriorizA equations, algorithm descriptions, and any assertions about actual PHP functionality before accepting the wiki as a fully validated specification.
