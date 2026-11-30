<h1>Descriminative AI vs Generative AI</h1> 
  
<h4>Descriminative AI</h4>    
 
1) It is used for classification and prediction 
2) it does not involve the role of prompt enginerring
3) Example - Spam detection ,sentiment analysis,Fraud detection etc.  

<h4>Generative AI</h4>
1) It generates the new content like images ,audios,videos etc
2) Prompt Engg. plays a pivotal role here,
3) example -Chatgpt(text generation),DAll-E(Image Generation) etc. <br><br>


<h4>Evolution : RNN,LSTM and Transformer </h4>

<h5>Phase 1: RNN (Recurrent Neural Network)</h5><br>
Their “memory link” was very weak.
If there is a long paragraph, RNN forgets what was written at the beginning by the time it reaches the end.
This issue is called the “Vanishing Gradient Problem.

<h5>Phase 2: LSTM (Long Short-Term Memory)</h5>

Concept:
An upgraded version of RNN.
“Gates” were added to help AI decide what information to remember and what to forget.

Problem:
It works sequentially (one word after another), so training is very slow.
And it still struggles to handle very long sentences properly.

<h5>Phase 3: Transformers (The Game Changer – 2017)</h5>

Concept:
Google released the paper “Attention is All You Need.”
Transformers introduced the Attention Mechanism.

Magic:
They process the entire sentence at once (in parallel), not word by word.
This makes them much faster and better at understanding context.

<h5>Summary:</h5>

The evolution of Generative AI goes like this:
RNN → LSTM → Transformer

<h4>Prompt Engineering</h4>
<h5>How Transformers makes Prompt Engineering Possible</h5>

<h5>1) long Context :</h5> Transformer can remember long prompt because it process words parallelly not sequentially.
<h5>2) Contexual Understanding :</h5> We can use one word in different-different context.
<h5>3) Few-short Learning :</h5> These models are trained on huge data so it can easily learn from new data.

NOTE ---> Parameter that primarily controls the randomness of output in a Large Language Model (LLM) is Temperature
key advantage of increasing the number of parameters in an LLM   --Improves ability to capture complex patterns










