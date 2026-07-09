# Seeing Machines
A Multimodal Archive Companion

## Semester Final Project


**Author:** Kathrin Kestel  
**Chosen level:** L1 – The Finder  
**Course:** CompSci for Designers 2  
**Study Program:** MA Design for Digital Futures  
**Institution:** TH Nürnberg, Fakultät Design  
**Semester:** 2nd  


<div class="teaser-grid">
  <img src="images/teaser1.jpg" alt="Teaser image 1">
  <img src="images/teaser2.jpg" alt="Teaser image 2">
  <img src="images/teaser3.jpg" alt="Teaser image 3">
</div>

*A strange little archive of furbies and long furbies, turned into a semantic search experiment.*

---

## Abstract

This project presents a semantic image search engine built over a personal archive. The corpus consists of photographs of furbies and long furbies, and the system uses a SigLIP embedding model to retrieve visually and semantically similar images from simple text queries.  

The project explores how a multimodal embedding model handles an unusual and highly specific visual collection, and whether it can distinguish the distinctive features of long furbies without becoming confused by their altered form. In practice, the model performed well on this corpus, suggesting that the archive is visually coherent enough for embedding-based retrieval while still being strange enough to make the experiment conceptually interesting. 

---

## Corpus

The corpus is a personal image collection of 145 images of furbies and long furbies from my Instagram account, @deathnoodle_factory. Long furbies are altered or extended versions of the Furby toy, where the body is elongated to create a strange, sculptural, and often humorous object; in this project, that unusual visual identity is part of the point of the archive. I chose this collection because it is unique, weird, and very specific, which made it a good test case for seeing whether an embedding model would be confused by an unconventional object category. 

To curate the corpus, I downloaded the images from my Instagram account, removed WEBP files so that the archive contained only JPG files, and reduced the overall number of images to a manageable set. I also removed duplicates using code by comparing image embeddings and filtering out images that were identical or very similar in embedding space. The final dataset is therefore a cleaned, coherent collection that is small enough to work with practically, but distinctive enough to support meaningful retrieval experiments. 

---

## Approach

The project follows a straightforward pipeline: images are embedded with SigLIP, text prompts are embedded with the same model, and cosine similarity is used to find the closest images. The results are shown in a Gradio interface. The interface design was kept simple, with only basic cosmetic improvements to make it clear and usable.  

![Pipeline](images/pipeline.png)

---

## Results

The Gradio interface includes a slider for the maximum number of images returned, from 1 to 8, and a second slider for the similarity threshold, which was set between 0 and 0.1 based on empirical testing. It was designed to dynamically return several pictures, while only showing images that meet the threshold; if fewer images qualify than the selected maximum, only those images are displayed, and if none pass the threshold, the interface shows a “no images found” message.

<img src="images/gradio_interface.png" width="100%">


### Retrieval Examples


Query 1: A long furby
![Query1](images/prompt1.png)

Query 2: A furby
![Query2](images/prompt2.png)

When the query includes “furby” or “long furby,” the model returns many relevant results, showing that it can successfully recognize long furbies as a distinct visual category. 

Query 3: A furby in a microwave
![Query3](images/prompt3.png)

Query 4: a microwave; threshold: 0.1
![Query4](images/prompt4.png)

Query 4: a microwave; threshold: 0.08
![Query4](images/prompt4_2.png)

When a more descriptive phrase such as “A furby in a microwave” is used, the first result is a microwave image, while the second microwave-related image appears only in fifth place. This suggests that “microwave” is less prominent in the results than “furby.” With the shorter query “a microwave,” the similarity threshold has to be lowered in order to return both microwave images. 

Query 5: A rabbit
<div class="results-grid">
  <img src="images/prompt5_1.jpg" alt="Result 1">
  <img src="images/prompt5_2.jpg" alt="Result 2">
  <img src="images/prompt5_3.jpg" alt="Result 3">
  <img src="images/prompt5_4.jpg" alt="Result 4">
</div>

The query “A rabbit” only starts returning results once the similarity threshold is lowered below 0.08. At higher thresholds, no images are shown; at 0.07, one result appears; at 0.06, two results are returned; and at 0.05, four results are shown. The last of these images is not actually a rabbit, but a furby with long, rabbit-like ears, which suggests that the model is responding to visual features rather than the object category itself.

Query 6: Colorful balloons; threshold: 0.068; 1 result
![Query6](images/prompt6.jpg)

The expected image shows up at a threshold of 0.068 and smaller.



Query 7: A car; threshold 0.01; 3 results
<div class="results-grid">
  <img src="images/prompt7_1.jpg" alt="Result 1">
  <img src="images/prompt7_2.jpg" alt="Result 2">
  <img src="images/prompt7_3.jpg" alt="Result 3">
</div>
The query only shows results at a very low threshold. They are quite car unrelated. Images 2 and 3 show a shopping cart, which at least has 4 wheels, however “top result has nothing to do with a car, which is to be expected at a low threshold.  


Query 8: green grass; threshold: 0.03; 1 result

![Query8](images/prompt8.jpg)

Even though several of the images inside the corpus show green grass in the background, the threshold must be very low to show results.  

Query 9: a cow on a field; threshold: 0.03; 2 results

![Query9](images/prompt9.png)

 
Showing the expected output, the cow furby.

Query 10: a cow furby on a field; threshold: 0.03; 5 results
<div class="five-results-grid">
  <img src="images/prompt10_1.jpg" alt="Result 1">
  <img src="images/prompt10_2.jpg" alt="Result 2">
  <img src="images/prompt10_3.jpg" alt="Result 3">
  <img src="images/prompt10_4.jpg" alt="Result 4">
  <img src="images/prompt10_5.jpg" alt="Result 5">
</div>
Adding “a furby” to the query rises the number of results from 2 to 5 with the same threshold.  

---

## Reflection

The biggest challenge in the beginning was fixing the image retrieval. The system returned images for queries, but the results often looked wrong or inconsistent; this felt like a model failure, but the root causes were implementation bugs and a highly homogeneous corpus that amplified small errors. The primary issue was a text-embedding bug: the processor was called with dynamic padding (padding=True) instead of the fixed-length padding the model was trained with, which systematically shifted text vectors and degraded retrieval quality. A secondary bookkeeping bug decoupled filenames from images by building the image list and the filename list in separate directory passes, which corrupted the reported rankings and documentation even when the visual matches themselves were correct, complecating the evaluation.  

Query: a cow on the grass

Results of the old code. Cosine similarity between -0.007 and -0.034
<div class="results-grid">
  <img src="images/reflection1_1.jpg" alt="Result 1">
  <img src="images/reflection1_2.jpg" alt="Result 2">
  <img src="images/reflection1_3.jpg" alt="Result 3">
</div>

Together these faults produced the impression that the model couldn't understand, what a furby is, yet most of the problem was upstream or in indexing rather than in SigLIP's visual understanding. Because the archive contains many visually similar furby and long-furby images, embeddings naturally cluster tightly and the retrieval ranking is sensitive to small perturbations; the padding bug moved queries into a slightly different region of embedding space, and any filename misalignment then made correct visual matches look incorrect in the logs and exported reports. Fixing the padding to use the model’s expected fixed length and unifying image+filename loading in a single ordered pass resolved the core issues. 

Results of the new code. Same query. Cosine similarity between 0.049 and 0.048
<div class="results-grid">
  <img src="images/reflection2_1.jpg" alt="Result 1">
  <img src="images/reflection2_2.jpg" alt="Result 2">
  <img src="images/reflection2_3.jpg" alt="Result 3">
</div>



After fixing the code, the query tests showed that the model was especially strong when the prompt matched the archive’s core subject matter. Queries containing “furby” or “long furby” returned many relevant results, which suggests that the system can recognize long furbies as a distinct visual category. More specific prompts such as “a cow furby” also worked well and produced the expected output. At the same time, the tests showed that broader or less direct queries often needed a much lower similarity threshold before useful results appeared. 

Other query tests highlighted the limits of the system more clearly. For example, “A furby in a microwave” returned a microwave image first, but the second microwave-related image only appeared much lower in the ranking, which suggests that “furby” dominated the results more than “microwave.” The query “A rabbit” also showed that the system was responding to visual features rather than only to object labels, since the last result was not a rabbit but a furby with long, rabbit-like ears. Even queries like “Green grass” and “A car” required very low thresholds to return results, and some of those results were only loosely related to the prompt. 

These results helped me understand that retrieval quality is not just a technical issue, but also a curatorial one. The corpus is highly homogeneous, with many visually similar furby and long furby images, so the embedding space tends to cluster them closely together. I improved the setup by cleaning the image set, removing duplicates, and refining the prompts and threshold settings, which made the retrieval behavior easier to interpret. Overall, the project showed me that embedding-based search can be effective, but only when the corpus, model, and queries are well matched. 

---

## Limitations

This project is limited by the size and consistency of the corpus, since the images are visually very similar and come from one personal collection. Because of that, some queries return results that are technically close in embedding space but not always the most meaningful matches for a human viewer. The system also depends on the quality of the embedding model, so unusual or highly specific objects like long furbies can still be difficult to separate perfectly.  

---

## AI Statement

I used AI tools to assist development, debugging, and writing throughout the project. Specifically, AI was used to generate and refine code snippets, to clean and format text for documentation, and to analyze the SigLIP run log to extract diagnostic statistics and interpret embedding-space behaviour. AI support helped identify issues (padding and filename alignment), confirm tokenizer behavior, and produce practical escalation advice (model/resolution upgrades and prompt templates) that guided further experiments and the final writeup. All final code, decisions, and curated images included in the submission were authored or verified by me; AI contributions were used as a productivity and analysis aid and are acknowledged here for transparency. 