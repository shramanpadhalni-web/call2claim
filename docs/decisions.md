# Decisions

| Choice | Instead of | What is good | What it costs |
|---|---|---|---|
| Code leads the talk, the model finds the words | one large prompt with tools | nothing is forgotten, the rules can be tested, the talk survives a dead model | a topic nobody thought of gets a general answer |
| Listen, think, speak: three steps | one model from sound to sound | words are checked before they are spoken, and each part can be exchanged | the tone of a voice gets lost on the way |
| A new sound only holds | stopping at each sound | coughs and "mm-hm" do no harm | more states to test |
| Rust at the edge, Python behind it | one language | the sound work is done in time for 1,000 calls on two cores, where Python was late for 6 to 7% of the pieces ([measured](../README.md#why-rust-and-why-python)) | two languages. For 20 calls Python would do |
| Ten small MCP servers | one large one | a mistake in one can't reach the tables of another | more to run |
| No tool takes an amount | checking amounts | there is nothing to talk a model into | |
| The claim is in the signed token | in the text of the task | an order hidden in a text has nothing to hold on to | tokens for each claim |
| Two agents without a language model | a model everywhere | exact, quick, testable | |
| The garage network is a real stranger | a function with its name | shows the difficult part: using an answer that can't be trusted | another container and network |
| Models on this computer | a paid voice service | no voice leaves it, and a call costs nothing | needs a graphics card, and the best paid voices are still better |
