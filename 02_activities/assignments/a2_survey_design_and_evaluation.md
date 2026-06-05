# Assignment: Questionnaire Design and Sample Evaluation

## Requirements

The goal of this assignment is to practice developing and evaluating sampling materials.

### Part A - Survey Design:

Select one of the scenarios below and design a survey to meet the need(s) outlined in the prompt.

1.	In two to three sentences, describe the purpose of your survey
2.	Describe your target population, sampling frame, sampling units, and overall sampling strategy.
3.	Write a 5-10 question survey to address your chosen scenario below.

##### Scenarios
1.	You work in the Human Resources Department at a large tech company. Over the past few months, the company has been experiencing a high turnover rate across many of its departments, specifically within the entry- and lower-level positions. The company wishes to understand why this turnover is happening, and what changes need to occur to improve employee satisfaction.
2.	You work for a Canadian national political party during a federal election. Throughout the campaign period, your party has seen relatively high approval ratings, but an opposing party is also polling favorably and may still have a chance to win the election. You are one month away from the election and you want to understand what voters want from your party and its leader in order to maintain your lead and eventually win the election.
3.	You are a student researcher in the sociology department at the University of Toronto. You are working on a research project that concerns the relationship between music taste and age. This involves both comparisons between different people of different ages and comparisons of the same individual at different ages during their lifetime. You wish to understand to what extent age influences music taste, specifically as it relates to perceptions of popular music. Your results will be written into an academic paper that you hope to publish.

### Part B - Survey Evaluation:

For the **Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (cycle 33)**, conducted by Statistics Canada find any and all available documentation for the data gathered and identify and describe the survey features indicated below.

1. Sample type
2. Sample size
3. Target population
4. Sampling frame
5. Survey mode(s) 
6. Timeline
7. Response rate
8. Weights
9. Data processing
10. Cleaning, imputation, etc
11. Sources of error
12. Limitations, known biases, etc
13. Link to documentation and any additional sources used


# Your Changes

## Part A - Survey Design: 

The number of your chosen topic: `1`

Describe the purpose of your survey:
```
The purpose of this survey is to understand why entry- and lower-level employees at a large tech company are leaving at a high rate. The survey will measure job satisfaction, workload, compensation, career development, manager support, inclusion, and intent to stay so that Human Resources can identify practical changes that may reduce turnover.
```

Describe your target population, sampling frame, sampling units, and observational units:
```
Target population: All current entry- and lower-level employees at the company, plus former entry- and lower-level employees who voluntarily left in the past 12 months.

Sampling frame: The company's HR information system for current employees and the HR exit/termination records for former employees. The frame should include department, job family, location/remote status, tenure, employment status, and contact information.

Sampling units: Individual current or former employees selected from the HR records.

Observational units: Individual current or former employees, since each person's satisfaction, work experience, and turnover reasons are being measured.

Overall sampling strategy: I would use a stratified random sample. Strata would be based on department/job family, location or remote status, tenure group, and employment status (current employee versus recent leaver). Recent leavers should be oversampled because their responses are especially important for understanding actual turnover; weights could be used afterward if HR wants estimates that represent the full target population. This strategy is appropriate because turnover may be concentrated in particular departments, roles, tenure groups, or work arrangements, and stratification helps ensure those groups are represented instead of being hidden in one company-wide average.
```

Your 5-10 question survey:
```
1. What is your current employment status with the company?
   - Currently employed
   - Left voluntarily in the past 12 months
   - Left involuntarily in the past 12 months

2. Which best describes your role level?
   - Entry-level individual contributor
   - Lower-level individual contributor
   - First-level supervisor/team lead
   - Other

3. Overall, how satisfied are/were you with your job at this company?
   - Very dissatisfied
   - Somewhat dissatisfied
   - Neither satisfied nor dissatisfied
   - Somewhat satisfied
   - Very satisfied

4. How manageable is/was your typical workload?
   - Much too light
   - Somewhat too light
   - About right
   - Somewhat too heavy
   - Much too heavy

5. How fair do/did you feel your total compensation is/was compared with similar jobs outside the company?
   - Much less fair
   - Somewhat less fair
   - About the same
   - Somewhat more fair
   - Much more fair
   - Not sure

6. To what extent do/did you agree with this statement: "I can/could see a clear path for career growth at this company."
   - Strongly disagree
   - Somewhat disagree
   - Neither agree nor disagree
   - Somewhat agree
   - Strongly agree

7. How often does/did your direct manager provide useful feedback and support?
   - Never
   - Rarely
   - Sometimes
   - Often
   - Very often

8. How included and respected do/did you feel on your team?
   - Not at all included/respected
   - Slightly included/respected
   - Moderately included/respected
   - Very included/respected
   - Extremely included/respected

9. If you are currently employed, how likely are you to look for a job outside the company in the next six months?
   - Very unlikely
   - Somewhat unlikely
   - Neither likely nor unlikely
   - Somewhat likely
   - Very likely
   - Not applicable; I already left

10. What is the most important change the company could make to improve retention among entry- and lower-level employees?
    - Open-ended response
```

## Part B - Survey Evaluation:

Identify and describe survey features:

```
Survey evaluated: Statistics Canada, Canadian General Social Survey on Giving, Volunteering, and Participating, 2018 (Cycle 33).

1. Sample type: This was a cross-sectional sample survey using a stratified probability design. It used a two-stage design: first, groups of telephone numbers associated with addresses were sampled; then one eligible person aged 15 or older was randomly selected within the household. The design also used "rejective sampling": all volunteers completed the long questionnaire, while non-volunteers were randomly assigned to a long or short interview.

2. Sample size: Statistics Canada reports an approximate field sample of 50,000 units. About 40,000 invitation letters for the electronic questionnaire were sent, and the expected number of completed questionnaires was 24,000. The official methodology page reports the overall response rate as 41.9%.

3. Target population: Persons aged 15 years and older living in the ten Canadian provinces. The survey excludes full-time residents of institutions. The PUMF documentation page also notes that the survey excludes residents of Yukon, the Northwest Territories, and Nunavut.

4. Sampling frame: The frame combined landline and cellular telephone numbers from the Census and administrative sources with Statistics Canada's dwelling frame. Records were groups of one or more telephone numbers associated with the same address, or a single telephone number when no address link could be made.

5. Survey mode(s): Data were collected directly from respondents either through an electronic questionnaire or by computer-assisted telephone interviewing (CATI). Respondents could answer in English or French. Proxy responses were not allowed.

6. Timeline: The reference period was the 12 months before the interview date. Data collection ran from September 4, 2018 to December 28, 2018. The data were released on January 26, 2021.

7. Response rate: The overall response rate was 41.9%.

8. Weights: The microdata file includes the person-level weight WGHT_PER, used to estimate the number of non-institutionalized persons aged 15 or older with selected characteristics. Weights adjusted for the sampling design, rejective sampling of non-volunteers, nonresponse, province-age-sex totals, and income distribution compared with the 2017 Canadian Income Survey. Bootstrap weights were also created for design-based variance estimation.

9. Data processing: Processing used Statistics Canada's SSPE generalized processing steps and utilities. Automatic and manual edits were applied at macro and micro levels, including family, consistency, and flow edits. The CATI system included programmed range checks and questionnaire-flow checks, and head office reviewed interviewer comments and performed additional edits.

10. Cleaning, imputation, etc.: Most imputation used donor records selected through a score function based on similarity between recipient and donor records. If donor imputation could not be used, mean imputation from a donor pool was used. Imputation was done in nine steps covering personal/family income, formal volunteering, informal volunteering, donation variables, and solicitation methods. Income data were linked to tax records where respondents did not object; 2017 T1FF data supplied personal income for 81.9% of respondents and family income for 81.7% of households, with missing income imputed.

11. Sources of error: The survey is subject to sampling error because it is based on a sample rather than a census. Statistics Canada used bootstrap methods to estimate sampling variability. Non-sampling error sources include imperfect coverage, nonresponse at the household and individual levels, response errors, and processing errors.

12. Limitations, known biases, etc.: Coverage error is possible because households without telephones, or with telephone services not covered by the frame, were excluded from the survey population even though weights were adjusted to represent the target population. Nonresponse bias is also possible; Statistics Canada adjusted weights for nonresponse and used administrative data such as income and household composition to model and adjust nonresponse. Estimates for small subgroups may have high sampling variability, so bootstrap weights should be used when making inferences.

13. Documentation and sources used:
    - Statistics Canada survey methodology page: https://www23.statcan.gc.ca/imdb/p2SV.pl?Function=getSurvey&Id=796234
    - Statistics Canada PUMF documentation and user guide catalogue page: https://www150.statcan.gc.ca/n1/en/catalogue/45250011
    - Statistics Canada 2018 issue page for the PUMF documentation and user guide: https://www150.statcan.gc.ca/n1/en/catalogue/452500112021001
    - Statistics Canada General Social Survey PUMF overview page: https://www150.statcan.gc.ca/n1/pub/45-25-0001/index-eng.htm
```

## Rubric

-	All required components are present and complete **Complete / Incomplete**
-	Choice of sampling strategy for Part A is justified and related to survey purpose **Complete / Incomplete**
-	Information for Part B is complete and correct **Complete / Incomplete**

## Submission Information

🚨 **Please review our [Assignment Submission Guide](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md)** 🚨 for detailed instructions on how to format, branch, and submit your work. Following these guidelines is crucial for your submissions to be evaluated correctly.

### Submission Parameters:
* Submission Due Date: `23:59 - 09 February 2026`
* The branch name for your repo should be: `assignment-2`
* What to submit for this assignment:
    * This markdown file (a2_survey_design_and_evaluation.md) should be populated and should be the only change in your pull request.
* What the pull request link should look like for this assignment: `https://github.com/<your_github_username>/sampling/pull/<pr_id>`
    * Open a private window in your browser. Copy and paste the link to your pull request into the address bar. Make sure you can see your pull request properly. This helps the technical facilitator and learning support staff review your submission easily.

Checklist:
- [ ] Create a branch called `assignment-2`.
- [ ] Ensure that the repository is public.
- [ ] Review [the PR description guidelines](https://github.com/UofT-DSI/onboarding/blob/main/onboarding_documents/submissions.md#guidelines-for-pull-request-descriptions) and adhere to them.
- [ ] Verify that the link is accessible in a private browser window.

If you encounter any difficulties or have questions, please don't hesitate to reach out to our team via the help channel in Slack. Our Technical Facilitators and Learning Support staff are here to help you navigate any challenges.
