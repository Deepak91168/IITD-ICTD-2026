# ICTD 2026: components, marks, and project feedback

This page shares Deepak Singh’s own evaluation to help future ICTD students understand the assessed components and learn from the feedback. It includes no other student’s marks or project comments. The sources are the individual-marks email dated 30 November 2026 and the supplied final-part evaluation row for `infrastructure_rural_and_last_mile_network_connectivity_measurement`. The original multi-project sheet and email screenshot are not uploaded.

These are historical 2026 results, not a promise of the assessment structure for future offerings.

## Individual component breakdown

The following scores are transcribed from the individual-marks email. The email does not give a complete set of maximum marks or a normalization formula. In particular, methodology **11** is the awarded score; assuming a maximum of 15 would be speculation. Unknown maxima are left unconfirmed rather than used to calculate a course percentage or grade.

| Component (email label) | Awarded score | Related material |
| --- | ---: | --- |
| Problem discovery | 10 | [Stage I](../materials/project/presentations/stage-1.pdf), [position paper](../materials/project/reports/position-paper.pdf) |
| Methodology | 11 | [Stage II](../materials/project/presentations/stage-2.pdf), [Stage III](../materials/project/presentations/stage-3.pdf) |
| Implementation | 10 | [Portal experiment code](https://github.com/Deepak91168/gov-portal-network-study), [M-Lab analysis](../mlab-network-analysis/README.md) |
| Final presentation | 10 | [Final slides](../materials/project/presentations/final-presentation.pdf) |
| Final report | 60 | [Final report](../materials/project/reports/final-report.pdf); detailed rubric below |
| Paper presentation | 10 | [Mahimahi presentation](../materials/paper-presentations-and-critiques/mahimahi-paper-presentation.pdf) |
| Devil’s advocate | 9 | [Paper critique](../materials/paper-presentations-and-critiques/devils-advocate.pdf) |
| Attendance pre-mid (7) | 7 | No separate artifact |
| Attendance post-mid (8) | 6 | No separate artifact |
| Papers reviewed | 7 | No separate artifact included |
| Review score | 6 | No separate artifact included |

The attendance headings preserve the parenthetical numbers printed in the email. The document links are a navigation aid, not a claim that the email explicitly maps each submission to a rubric category. The final-report breakdown below explains the same 60 points shown above; it is not an additional component to add again.

## Final-part evaluation: last-mile connectivity project

Evaluation-sheet identifier: `infrastructure_rural_and_last_mile_network_connectivity_measurement`.

Project theme: rural and last-mile network connectivity measurement, with the submitted report titled **How Poor Can the Network Be Before Digital Government Stops Working?**

| Evaluation criterion (sheet label) | Awarded score |
| --- | ---: |
| Core problem addressed | 10 |
| Feedback taken into account | 10 |
| Impact evaluation plan | 10 |
| Method richness | 10 |
| Method correctness | 10 |
| Report quality | 10 |
| **Total** | **60** |

The supplied row records six scores of 10 and a total of 60. It does not supply a separate maximum-score row. These assessment scores should be read alongside the comments: they do not mean the final predictive models worked well.

## Instructor’s final remarks — verbatim

The three comments below reproduce only this project’s comments as supplied, without rewriting the wording. Bullet formatting has been converted to blockquotes for readability.

> Excellent effort with careful reworking when things went wrong. Would have been great if the final models would have worked well.

> Will be good to reflect in hindsight of what could have been better. IMO, too much effort was spent on identifying the band precisely when the failures went up. It is important to keep in mind that the definition of a failure is somewhat subjective, E.g. overall response time beyond 15-20sec can be considered as a failure too. Similarly, early on in the project too much time was spent on characterizing the network profile; glad that an easy way out was taken for subsequent work. This reflection will help you mature as a researcher of when to go deeper and when to move on

> More effort should instead have been spent on getting the model right. I think a lot more experimentation could have been done here, on spatial and temporal aggregation of features and bring in more socio-economic data. I also did not understand why the number of useful datapoints dropped so much. You should reflect if some quick rework can bring more datapoints and improve the models. It is a genuine problem to build maps of network performance and use them to infer where and when critical application services will be able to work.

## Lessons for future projects

The points below are a summary of the feedback, not additional instructor quotations:

- Define application usability and failure early. Technical workflow completion and an acceptable user response time answer different questions; the feedback suggests considering a 15–20 second response-time threshold.
- Budget research time deliberately. Precise threshold refinement and detailed network characterization should leave enough time to develop and evaluate the main model.
- Experiment with spatial and temporal feature aggregation and relevant socio-economic context when predicting network performance.
- Audit sample loss during cleaning, aggregation, and feature joins. Explain why usable observations disappear and investigate whether reasonable rework can retain more data.
- Reflect on both successful execution and unresolved modeling weaknesses. The broader goal remains useful: infer where and when critical digital services can work from maps of network performance.
