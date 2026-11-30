Starting a research project using NASA’s public spaceflight biology data. Plan: compare gene-activity data from plants on different space missions to see if there’s a pattern that shows up more than once. Today: made the GitHub repo and wrote this first entry, signed up for GL4U enrollment, to be decided and accesible in 24-48 hours. 



OSD 321 - Finding: Arabidopsis seedlings were grown in 4 groups — normal plants on Earth, normal plants on the ISS, plants missing the UPR gene (a stress-response gene) on Earth, and the same gene-missing plants on the ISS. Going to space changed the activity of hundreds of genes in general, for both plant types. But the more interesting part: on Earth, the gene-missing plants already had somewhat different gene activity than normal plants (makes sense, they're missing a gene). In space, though, that difference between the two types mostly disappeared — they ended up looking more similar to each other than they did on the ground. This suggests some other gene or pathway stepped in to cover for the missing UPR gene specifically under spaceflight stress. Real finding.

OSD-480 - Finding: The Arabidopsis Thalania plant was studied with the same procedure including a control group present on Earth
with the normal and the mutant. In this case however the experiment revolved around a attribute of the plant called the statoliths, 
which measure the direction of gravity and cause plants to grow in a specific way. Using a machine on the ISS to change the evnironment to different gravity leves,
the plant was tested to see how it responded to those different levels with a mutation that got rid of the statolith, in means to understand whetheer there was separate system for sensing gravity besides the statoliths. Result: they found evidence that plants do have two separate gravity-sensing systems, not just one — meaning even without statoliths, some other pathway can still partly tell the plant which way is down.

OSD-678 – Finding: Arabidopsis plants were grown on the ISS and compared to ground controls, but this study tested three plant types at once instead of two — two normal varieties (called Col-0 and Ws) and a mutant called phyD, which is missing a gene that lets the plant sense light. They also grew the plants two ways: in regular light and in complete darkness, and compared gene activity in the leaves versus the root tips. Leaves changed a lot more gene activity in response to spaceflight than roots did. For normal plants, light-grown leaves changed about 10 times more genes than dark-grown leaves — meaning light made a huge difference in how the plant reacted to being in space. The light-sensing mutant (phyD) did not follow that same pattern — in light, it was missing many of the genes that normal plants use to adjust to spaceflight, showing that this light-sensing gene really matters for how well a plant copes with space. There was also a small group of genes that changed in all three plant types no matter the lighting, linked to sensing light, fighting off threats, and handling cell stress — but strangely, these same genes were turned up by light and turned down by darkness, or the other way around, depending on the lighting condition. Real finding: light conditions change not just how much, but which genes a plant uses to cope with spaceflight.


New Articles:

1. https://pmc.ncbi.nlm.nih.gov/articles/PMC10027818/ -
In this article, the scientists acknowledged the fact that plants in spaceflight are influenced by many other things and its not just the gravity component. For example there are things such as weaker gravity, the hardware used, radiation, and other forms of affecting factors. The question that the scientists set to answer was whether gene changes are really caused by spaceflight or by how the experiment was run. So the scientist decided to take 15 Arabidopsis space flight experiments from NASA data set and re-ran all of the raw data through an identical system, where no external factors were different. They found that how study being run mattered more than space itself, and no single gene was changed in either of the studies, indicating not a clear direction. There are six total gene shared across the three studies, which were HSP101, COR78, PRX39, ABS4, AAP2 and MAGL4 and several of them were linked to stress, heat protection, and the cell wall. Broad themes: stress response, photosynthesis, oxidative stress (damage from reactive molecules), and cell wall changes. Possible Limits to the experiment were that the seedlings were relatively new and it was only the Arabidopsis plant with a few samples per experiment, meaning room for error with the smaller data set. 

2. https://www.frontiersin.org/journals/astronomy-and-space-sciences/articles/10.3389/fspas.2022.964657/full - 
This article is more review and the scientists didn't run their own experiments, but they instead gathered a bunch of different studies on how genes change when there is less gravity, and then measured which patterns showed up the most. They were trying to answer whether plants responded in terms of their genes, turning on and off in space and what was missing in the research. They found that the changes in the plants stress responses were the most common factor. Also they found that different varieties of the plant respond differently, for example, their leaves and roots had different gene changes, making it hard to tell whether a changes from micro gravity or from possible equipment, error. Things the scientists said are still unknown or missing: how the response unfolds over time, what happens in plants other than Arabidopsis (only three studies used other plants), and tissue-specific changes, since most studies used whole seedlings.

My data sets:



OSD-321: From SpaceX-12 in 2017, Studied Stress reponse in plant cells (UPR), can compare in space vs on the ground, 44 samples, RNA-seq

OSD-480: From SpaceX-13 in 2017-2018, Studied how plants sense gravity, can compare reaction in microgravity vs. 1g (centrifuge) or normal plant vs pgm-1 mutant, 400 samples, RNA-seq

OSD-678: From SpaceX-3 in 2014, Studied how light changes the plant's response in space, can compare light vs. dark effect in 3 plant types, 36 samples, RNA-seq



More Articles:

3. https://pmc.ncbi.nlm.nih.gov/articles/PMC7987364/
4. https://pmc.ncbi.nlm.nih.gov/articles/PMC11303767/
5. https://pmc.ncbi.nlm.nih.gov/articles/PMC5491145/


Nov 15, 2026 – Dr. Barker's advice

Dr. Richard Barker (Purdue) said he will mentor me. Dr. Gilroy introduced us. Dr. Barker helped run the big NASA plant meta-analysis I read.

What he told me:

- Start with the processed files that NASA already made.
- Redoing the raw data adds extra work I don't need yet.
- Look at groups of genes, like stress genes or cell wall genes.
- Don't just look at one gene at a time.
- Do a clean job on my 3 datasets (OSD-321, OSD-480, OSD-678).
- A small project done well is better than a big messy one.
- I can pick one factor, like light, and see which pathways go with it.
- Plants from different missions often don't respond the same way.
- Showing what is different is still useful.
- Keep doing GL4U, but R is not required. Email him when I get stuck on my first coding problem.

My question might change. It may now be "which pathways are the same and which are different across my 3 missions?"

What worked:

I picked 3 datasets and wrote an entry for each.
I found a mentor, Dr. Barker.
I read the meta-analysis and the review. 
I learned that how a study is run can matter as much as spaceflight.

What's still open:

I'm behind on GL4U (Modules 2 and 3).
I need to write my one-paragraph question.
I haven't looked at any real data in R yet.
7 mentors haven't replied, so I should follow up once.
I haven't heard back about the AWG.

Biggest problem: school got busy and I lost a week.
Plan: do a little each day instead of waiting for a big block of time.

More Articles: 

1. Angelos et al. 2021, Astrobiology (the paper behind OSD-321)

This paper tested whether the UPR stress pathway controls how plants change their genes in space. Going to space changed the activity of hundreds of stress genes. On Earth the UPR-mutant plants had different gene activity than normal plants, but in space the two types looked mostly the same. The authors think space turns on other pathways that cover for the missing UPR genes.

2. Zhou, Ferl and Paul 2024, npj Microgravity (the paper behind OSD-678)

This paper looked at how light changes a plant's gene response to space. Leaves changed many more genes than root tips. Normal plants grown in light changed about 10 times more genes than plants grown in the dark. Few genes changed in both light and dark, and the light, defense and stress pathways went in opposite directions depending on the light.



