## Iteration II.

### Worksheet

| Week  | Hours | Issue  | Description  | Evidence  |
|---|---|---|---|---|
|  Week&nbsp;6. | 6 | [(SCA11)](https://seer.ecs.baylor.edu/youtrack/issue/SCA-11), [(SCA20)](https://seer.ecs.baylor.edu/youtrack/issue/SCA-20) | Developing the idea and preparing proposed method|
|  Week&nbsp;7. |  7 | [(SCA12)](https://seer.ecs.baylor.edu/youtrack/issue/SCA-12)  | Preparing presentation and documentation, 1. phase, adding comments  |  [presentation](https://docs.google.com/presentation/d/1-T44Cxq7X52LERrXDD_uj5Xc_rssStv_TPEnBCTDnP4/edit?usp=sharing) |
|  Week&nbsp;8. | 5 |[(SCA16)&nbsp;Entropy Detection](https://seer.ecs.baylor.edu/youtrack/issue/SCA-16) |  Exteded project to be able to use different algorithms, for instance entropy for our evaluation method | [e04fb2e](https://github.com/johnsimmons2/heuristic-dl/commit/e04fb2ec4a3d3799196e40e39139e533c14f0000)
|      | 8 |  | Preparing presentation and documentation, 2. phase, adding comments | [presentation](https://docs.google.com/presentation/d/1-T44Cxq7X52LERrXDD_uj5Xc_rssStv_TPEnBCTDnP4/edit?usp=sharing) |
|  SUM | 26  |   |   |   |

### Kanban Tasks
|Code|Name|Description|Asigned To|Status|
|---|---|---|---|---|
|SCA-20|Filters / Convolutions for nested classifications|We need to have some sort of convolution or filter on the input vectors to be able to recognize not only if a line of code is 80% loop and 20% conditional, for example, but also that if it were a loop as it suggests that it is say 95% for loop, 3% while, 2% do while, etc. Essentially: investigate methods of convolution and creating deeper classifications.|Jan|Backlog|
|SCA-12|Discover a worthy DL Model|We need to have a deep learning model that supports our system. Currently we are using 3 layered sequential network with 64 nodes each and are only comparing tokens|Jan|In Development|
|SCA-16|Entropy Detection|Given code that has been classified line by line, detect the entropy with experimental weights|Jan|In Development|
|SCA-11|Creating a proposed classification model|We need to have distinct categories for classifying lines of code|Jan|Review|
### Contribution Statistics
* creating proposed method and creating presentation with the idea
* 1 git commits
* many hours of learning how to use tensorflow with Python
* many hours brainstorming with Jonathan


