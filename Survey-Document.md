# Survey on Crowd-based Requirements Engineering

## 1. Introduction

In the success of a system development, Requirements Engineering (RE) plays a very critical and effective role. However, it is also really important to keep RE activities in an optimum balance between its coverage (such as breadth and depth of requirements) and project constraints (such as time and cost). There is an ongoing tension between keeping depth in an effective level and remaining at a sufficient level of abstraction. And in order to cover the breadth of requirements while remaining at a reasonable cost levels, smaller groups of stakeholders are selected and this may cause only implicitly covered requirements. To tackle these issues, this process can take advantage of automated approaches such as crowd-based RE. In this survey, we'll focus on how a system development process make use of crowd-based RE activities.

Crowd-based requirements engineering (CrowdRE) is a generic term for automated or semiautomated approaches to gather and analyze information from a crowd to derive validated user requirements.[1] Based on this description the main concerns of a CrowdRE process are:

* Getting the feedback in a controlled process
* Analyzing the feedback in order to produce meaningful, refine outputs

In the next section, we'll focus on the concept of CrowdRE process.

## 2. Concept of CrowdRE
In terms of CrowdRE, a crowd is a group of people where these people have a common interest in a product. Fair enough, a crowd is the initial component of a CrowdRE process. The main idea behind CrowdRE is to collect usable information from this crowd and transform that feedback into a meaningful and refined requirements. Once you have the crowd, next up, there must be a way for this crowd to give feedback for that particular product such as a feedback tool or a survey or the usage data that every individual in the crowd produces. App stores, product forums and social media platforms such as Twitter can be considered as a feedback channel.[1] Gamification is another approach in CrowdRE for gathering user feedbacks. In addition, some products have a built-in feedback module and/or they ask users' consents to monitor and collect their usage data. For example in MS Office you may seen the following dialog:

![Figure 1 - MS Excel Help Us Improve Dialog](https://raw.githubusercontent.com/tallrye/swe578/master/assets/microsoft_hep_us_imrpve.jpeg)

In order to analyze the feedback gathered from the channels mentioned above, the CrowdRE uses approaches such as, including but not limited to, linguistic analysis techniques like text-mining, sentiment analysis, irrelevant feedback filtering and structured techniques like bug reports and feature requests. [1]






_1. E. C. Groen et al., "The Crowd in Requirements Engineering: The Landscape and Challenges," in IEEE Software, vol. 34, no. 2_



