# Imran

I'm a self-taught software developer from Bishkek, Kyrgyzstan. I build tools for investigating incidents and comparing software builds. I also study how language models choose between implementations that pass the same test.

I like starting with a small discrepancy. Two builds of a thumbnail tool agree on an 11-pixel image. Give them 9 pixels and one returns 6 while the other returns 7. [Here's where the extra pixel comes from.](https://github.com/Imranqsl212/ReverseMaxxing#where-did-the-extra-pixel-come-from)

[Portfolio](https://imranqsl212.github.io/cvv/en.html) · [Резюме на русском](https://imranqsl212.github.io/cvv/) · [GoPark ride demo](https://imranqsl212.github.io/GoPark-Project-Frontend/) · [Econlyx lessons](https://imranqsl212.github.io/kazyna/)

## Selected work

| Project | A question you can explore |
| --- | --- |
| [Blue SOC](https://github.com/Imranqsl212/BlueTeam-SOC) | Three exports triggered one alert. Which request matters, and how do you turn it into a regression test? [Try the investigation](https://imranqsl212.github.io/BlueTeam-SOC/) |
| [ReverseMaxxing](https://github.com/Imranqsl212/ReverseMaxxing) | When a program's output changes, which function explains it? [Explore the call map](https://imranqsl212.github.io/ReverseMaxxing/demo/index.html#en) |
| [Python defaults](https://github.com/Imranqsl212/AiResearch) | What does a passing test miss when a model chooses a default? [Read the study across 30 Python libraries](https://github.com/Imranqsl212/AiResearch/blob/main/paper/caller_study/revision/intent/article.md) |
| [ICE news pipeline](https://github.com/Imranqsl212/Project3) | All 965 update fields were filled in. Why did only 962 parse as dates? [See the validation report](https://github.com/Imranqsl212/Project3/blob/main/reports/generated/VALIDATION_REPORT.md) |
| [The Ten-Minute Stanford](https://github.com/Imranqsl212/ten-minute-stanford) | Could you walk between classes in ten minutes? Alisher Sabitov and I modeled 283,079 possible transitions. [Explore the routes](https://imranqsl212.github.io/ten-minute-stanford/) |
| [Password length](https://github.com/Imranqsl212/PasswordLength-Research/tree/main/password-research) | How much can length alone tell us about the frequency of passwords? [See the aggregate analysis](https://github.com/Imranqsl212/PasswordLength-Research/blob/main/password-research/README.md#what-the-analysis-finds) |

## A few pieces of code

I pair each example with a test that explains the behavior I care about.

| Language | Implementation | Test case |
|---|---|---|
| Go | [Compare two minutes of API traffic](https://github.com/Imranqsl212/BlueTeam-SOC/blob/main/internal/servicesignals/comparison.go#L23-L43) | [Missing baseline](https://github.com/Imranqsl212/BlueTeam-SOC/blob/main/internal/servicesignals/comparison_test.go) |
| Rust | [Recover a collector’s position](https://github.com/Imranqsl212/BlueTeam-SOC/blob/main/endpoint/src/reliable.rs#L48-L73) | [Interrupted writes](https://github.com/Imranqsl212/BlueTeam-SOC/blob/main/endpoint/src/reliable.rs#L316-L382) |
| TypeScript | [Keep keyboard focus on a command](https://github.com/Imranqsl212/BlueTeam-SOC/blob/main/web/src/command/palette-selection.ts) | [A menu changes while open](https://github.com/Imranqsl212/BlueTeam-SOC/blob/main/web/src/command/palette.test.mjs) |
| Python | [Normalize URLs and dates](https://github.com/Imranqsl212/Project3/blob/main/src/ice_news_pipeline/normalize.py#L31-L81) | [Missing or malformed values](https://github.com/Imranqsl212/Project3/blob/main/tests/test_normalize.py#L12-L38) |
| JavaScript | [Compare fixed-width integer calculations](https://github.com/Imranqsl212/ReverseMaxxing/blob/main/port/independent/web/width-model.js) | [Overflow and precision](https://github.com/Imranqsl212/ReverseMaxxing/blob/main/tools/width-model.test.mjs#L16-L53) |
| Swift | [Save a document on macOS](https://github.com/Imranqsl212/ReverseMaxxing/blob/main/port/documents.swift) | [An external edit with the same file size](https://github.com/Imranqsl212/ReverseMaxxing/blob/main/tools/mac/document_tests.swift#L37-L53) |

## Open source & teaching

In [Stockfish PR #7526](https://github.com/official-stockfish/Stockfish/pull/7526), I proposed a C++ fix to distinguish an omitted argument from an explicit depth of zero. The [regression test](https://github.com/official-stockfish/Stockfish/pull/7526/files) checks that the root counts as one node.

I’ve also mentored students at Codify. I speak Kyrgyz, Russian and English, and I’m open to internships and junior engineering roles.
