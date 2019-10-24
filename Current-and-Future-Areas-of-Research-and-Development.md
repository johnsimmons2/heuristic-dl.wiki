Below are listed future areas that we can develop and expand on in order to produce a more meaningful result from this project. We may either implement some of the following as time goes on or we may leave them as possible extensions into further research.

## Future Areas of Interest or Extensions
### Multiple interesting segments in a method
|Problem|Solution|
|---|---|
|There is a possibility our model currently does not address where a method may have multiple segments worth investigating, but our greedy, entropy maximizing function only takes into consideration one segment of maximum size in each method.|Use the entropy instead as a way of extracting segments to investigate but rather as a threshold marker for an entire method body. If maximum entropy > X for some X, then consider the whole method.|

### Meta-Patterns
|Problem|Solution|
|---|---|
|Currently, we evaluate lines of code individually and classify them. What if we could classify more about chunks of code within methods based on the patterns of activities within? What about classes based on their methods? Modules by their components?|Enhance the entropy detection algorithm and produce more convolutions that can gather these classified patterns as a whole and output descriptions and stereotypes for packages. This way developers can know many attributes about their code from these meta-patterns.|

### Quality Assurance
|Problem|Solution|
|---|---|
|Developers may want to know more about a system from a quick glance from a model, such as, show me where all the important lines are, or, tell me where these kinds of meta-patterns are occurring.|We could produce a model that tells developers where the impactful areas of code are so that they know where to look for bugs or where changes would have greater impact in a system. Generating the classifications we describe could provide many resources for developers.|
|Developers want to know if they are following best practice, this can reduce coupling, enhance cohesion, and etc. which benefits more than just the developers; also their employers.|We can utilize meta-patterns and perhaps meta-meta-patterns to describe classes as entities, controllers, services, etc. and with the help of neural networks provide a softmax probability distribution describing the behavior of every class as what it is most likely behaving as - this way developers may know if perhaps they are writing a controller to act too much as a service, and etc.|

## Un-addressed Issues that must be implemented
|Problem|Solution|
|---|---|
|Is running a deep learning model before _also_ running a code clone detection tool faster for a substantial interval? (e.g., is the speedup akin to a galactic equation's speedup?)|We must experimentally verify that there is an overall speedup to the system when running this tool to reduce the code base before turning over the reduced set to a code clone detection tool of any variety. Perform this by proving that given the time it takes to run a code clone detector t<sub>1</sub> on a codebase b and the time it takes to run the model on a codebase b being time t<sub>2</sub>, the time t<sub>1</sub>(b) > t<sub>1</sub>(b') + t<sub>2</sub> (where b' is the reduced codebase produced by our model in time t<sub>2</sub> - thus the addition)|
|Are the classifications and the entropic weights we assigned them valuable in producing meaningful results? Could the amount of segments omitted and thus not caught be reduced by new weights/classifications?|Tweak our classifications and weights for best results|
|Are we meaningfully analyzing lines of code or are we just asking for the machine to memorize patterns of bits?|Train the model based on word associations rather than tokens|