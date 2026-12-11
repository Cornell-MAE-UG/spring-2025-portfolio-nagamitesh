---
layout: project
title: 737 Max Learnings - Engineers and Society Summary
description: Summary of Learnings from Engineers and Society about the Boeing 737 Max Case
technologies: [Ethical Reasoning]
image: /assets/images/737max.jpg
---

I think that the two Boeing 737 MAX crashes did not come from just one bad sensor or one bad engineer. They instead came from a chain of decisions, and at several points someone knew something was wrong and chose not to say anything or fix it. In this essay I use the Luegenbiehl framework to pinpoint those moments, look at why engineers didn't act, and work out what would have prevented them. The references in this essay are from the readings we looked at in class with the addition of a DOJ press release about the acquittal of Mark Forkner. 
 
## Background
 
Boeing built the 737 MAX to keep up with the Airbus A320neo. Instead of designing a new plane, it put bigger engines on the 737 (Herkert et al., 2020). The new engines made the nose want to pitch up, so Boeing added software called MCAS to push it back down. Boeing told the FAA that MCAS was only a small change to an existing system. Its own 2013 meeting notes show why: calling MCAS new could bring "a greater certification and training impact" (DOT OIG, 2020).
 
In 2016, Boeing made MCAS a lot more powerful, raising its authority from 0.55° to 2.5° per activation. It still read from only one angle-of-attack (AOA) sensor, and Boeing took it out of the pilot manual (DOT OIG, 2020). Faulty AOA sensors then set off MCAS on Lion Air 610 in October 2018 and Ethiopian 302 in March 2019, and 346 people died (NTSB, 2019).
 
## Ethical issues and evidence
 
I started with ten ethical issues and narrowed them to three. I picked these because each one is a specific moment where people knew something was wrong, and the decision could have gone the other way.
 
1. **Disclosure.** Should Boeing's FAA liaisons have reported the MCAS expansion? I think this was the most pivotal moment. The FAA engineers certifying the plane and the people deciding pilot training never found out about it. They approved taking MCAS out of the manual based on its old limits (DOT OIG, 2020). Boeing's chief technical pilot later texted that he had lied to regulators "unknowingly," and he never corrected the record (FRONTLINE). He was acquitted of fraud in 2022 (U.S. DOJ, 2022).
2. **Continued flight.** Should the MAX have kept flying after the first crash? The FAA's own analysis put the risk at more than 26 times its guideline and predicted about 15 more fatal accidents. The FAA still let the plane fly while Boeing worked on a fix (DOT OIG, 2020).
3. **Training promises.** Should Boeing have promised airlines that no simulator training would be needed? Boeing would have owed Southwest $1 million per plane if simulator training was required (FRONTLINE). The training that got approved never mentioned MCAS (DOT OIG, 2020).
 
The technical evidence backs this up. Boeing rated an MCAS misfire as only "major," because it assumed pilots would react right away. Its simulator tests never used a bad AOA reading, so they missed the alarms that overwhelmed both crews (NTSB, 2019).
 
## Assumptions and definitions
 
Not every fact is known, so I made a few reasonable assumptions. Based on the Southwest contract and Boeing's culture, I assume executives pushed engineers hard to cut cost and time. I also assume the FAA's review was shallow because it leaned on Boeing. By the end, the FAA had handed all 91 certification plans to Boeing's own representatives (DOT OIG, 2020). That is the opposite of how engineering standards are normally set, where balanced committees make sure no single interest takes over (Yates & Murphy, 2019).
 
How you define key words changes the verdict. Boeing justified pulling MCAS from the manual by calling it "transparent," but it meant invisible to pilots (DOT OIG, 2020). To the public and the victims' families, transparent means openly disclosed. "Compliant" works the same way. The FAA followed its process, so the MAX technically passed. If you only look at the rules, the program was a success. If you look at safety, it was a complete failure. I use the public meanings, because that is what people expect from engineers who certify planes.
 
## Ethical analysis
 
All three issues come down to ASME Canon 1, which says public safety is paramount, against Canon 4, which says to be a faithful agent of your employer. I don't think loyalty to Boeing justified hiding the MCAS change from regulators. It also didn't justify keeping a risky fleet in the air, or leaving pilots in the dark about a system that could override them. The NTSB says designs should limit the damage from human error (NTSB, 2019), and that can't happen if pilots don't know the system exists. Ideally, Canon 1 should have won. In practice, Canon 4 won, because engineers couldn't overrule the executives.
 
Herkert et al. (2020) call this the "problem of many hands," where so many people are involved that no one feels responsible. They argue that this isn't an excuse, and I agree. Relying on one sensor was a bad enough call that any competent engineer should have seen the problem. For life-critical systems, Canon 1 should always come first.
 
## Constraints and prevention
 
Engineers were up against real constraints. Executives made the training promise, not engineers. Rick Ludtke, an engineer on the MAX, called the program a "pressure cooker" (FRONTLINE). Almost 40% of Boeing's delegated staff said they had faced situations they saw as potential undue pressure (DOT OIG, 2020). After the 1997 McDonnell Douglas merger, Boeing's leadership shifted from engineering toward finance (Herkert et al., 2020). MCAS information was also spread across so many documents and offices that no one saw the whole picture (DOT OIG, 2020).
 
To prevent this from happening again, changes are needed at three levels:
 
- **Individual:** ethics training that builds moral courage, and the habit of putting concerns in writing (Herkert et al., 2020).
- **Organizational:** lead engineers who report to the chief engineer instead of business managers, and real protection for people who speak up (Herkert et al., 2020; DOT OIG, 2020).
- **Systemic:** FAA oversight based on risk, real testing of how pilots respond, and clearer cockpit alerts (NTSB, 2019). Certification should also be balanced between stakeholders, so the manufacturer isn't checking its own work (Yates & Murphy, 2019).
 
## Conclusion
 
The crashes came from decisions that each seemed reasonable on their own, but at every step Canon 1 lost to Canon 4. Boeing has now started working on a clean-sheet replacement for the MAX while the FAA loosens its oversight (Katz & FitzGerald, 2025), so these lessons are about to be tested again.
 
As I start my career in aerospace, I'm taking three things from this case. When a design changes, ask who else needs to know. When a concern gets brushed aside, write it down and push it further. And when a number says a risk is acceptable, ask who decided that.
 
## References
 
- Herkert, J., Borenstein, J., & Miller, K. (2020). The Boeing 737 MAX: Lessons for engineering ethics. *Science and Engineering Ethics, 26*, 2957–2974.
- U.S. Department of Transportation, Office of Inspector General. (2020, June 29). *Timeline of activities leading to the certification of the Boeing 737 MAX 8 aircraft and actions taken after the October 2018 Lion Air accident* (Report No. AV2020037).
- National Transportation Safety Board. (2019, September 19). *Assumptions used in the safety assessment process and the effects of multiple alerts and indications on pilot performance* (Safety Recommendation Report ASR-19-01).
- *Boeing's fatal flaw: A comprehensive report on the 737 MAX crisis.* Based on the PBS FRONTLINE documentary *Boeing's Fatal Flaw*.
- Yates, J., & Murphy, C. N. (2019). Introduction. In *Engineering rules: Global standard setting since 1880*. Johns Hopkins University Press.
- Katz, B., & FitzGerald, D. (2025, September 29). Boeing has started working on a 737 MAX replacement. *The Wall Street Journal*.
- U.S. Department of Justice. (2021, October 14; updated March 23, 2022). [Former Boeing 737 MAX chief technical pilot indicted for fraud](https://justice.gov/opa/pr/former-boeing-737-max-chief-technical-pilot-indicted-fraud).
- ASME. *Code of Ethics of Engineers*.