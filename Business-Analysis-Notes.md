# [Business Analysis Page](https://github.com/orgs/Chawla-Media/projects/1/views/1?pane=issue&itemId=18602446)

# Business Requirements Specification (BRS)

The Business Requirements Specification (BRS) describes the organization's motivation for the system's development or change, defines processes and policies under which the system is used, and documents the top-level requirements from the stakeholder perspective. The BRS also describes how the organization is pursuing this new business or changing the current industry in order to fit a new business environment.

# Reading Notes

## SWEBOKwiki Business or Mission Analysis
Link: https://www.sebokwiki.org/wiki/Business_or_Mission_Analysis

**Purpose and Definition**

Mission Analysis is part of the set of systems engineering activities in which the problem and needs of a business and stakeholders are examined.
The purpose of MA is to understand a mission problem or opportunity, analyze the solution space, and initiate the life cycle of a potential solution that could address the problem or take advantage of an opportunity.
Mission Analysis focuses on the problem space, rather than the solution. It is usually displayed as what the business is trying to solve without much detail about how it hopes to complete this.


**Principles and Concepts**

A part of MA is creating a Concept of Operations document that describes the organization's assumptions or intent in regard to an overall operation or series of operations within the business.
To determine technical solutions for the enterprise, systems engineering leaders, enterprise leaders, and operations analysts come together to understand:

	• The enterprise ConOPs and future mission, business, and operational objectives.
	• The characterization of concepts and objectives like constraints, resources, risks, and assumptions.
	• How missions and operations are currently conducted as well as what is missing in those areas.


Periodically, enterprises re-evaluate their strategy when it comes to their mission, vision, and positioning to accomplish their goals. The figure below shows such process:

![image](https://user-images.githubusercontent.com/69911814/213960822-a953c2b0-6e15-44dd-8dd8-36b5c6b504d3.png)

This process ensures that the business is ready for the future and has a plan for upcoming changes that might occur in the solution space.


**Process Approach**

It is necessary to perform the following activities and tasks during the Mission Analysis process:

	1. Review and understand the enterprise mission, vision, and concept of operations.
	2. Identify and define any gaps and opportunities related to future evolution of the strategy.
		a. Identify problems and opportunities in the existing system, analyze the context of the situation, and define all of these without focusing on a solution yet.
	3. Examine and evaluate the solution space.
		a. Identify main stakeholders, potential use cases, candidate solutions that might fix the problem, existing products that might address current needs, and deduce what services may be needed.
	4. Perform modeling, simulation, and other techniques to understand the feasibility and value that comes with each alternative solution.
	5. Define basic operational concept or market strategy or business models.
	6. Evaluate the set of alternatives and select the best.
	7. Provide feedback on said alternative and further actions that will be taken.
	8. Define preliminary deployment concept, preliminary support concept, and preliminary retirement concept.

Mission Analysis Artifacts: revisions to ConOps, business needs, trade study results, a set of business requirements, life-cycle concepts.

Methods and Modeling Techniques: use case analysis, funtional analysis, modeling, simulation, prototyping, workshops, and benchmarking.

More examples are provided on the SEBok wiki.

## 29148-2018 6.2 Business or Mission Analysis Process

**Purpose**: the purpose of the Business or Mission Analysis process is to define the business or mission problem or opportunity, characterize the solution space, and determine potential solution classes that could address a problem or take advantage of an opportunity.

The results of Business/Mission Analysis are:

	a. The problem of opportunity space is defined.
	b. The solution space is characterized.
	c. Preliminary operational concepts and other concepts in the life cycle stages are defined.
	d. Candidate alternative solution classes are identified and analyzed.
	e. The preferred candidate alternative solution classes are selected.
	f. Any enabling systems or services needed for business/mission analysis are available.
	g. Traceability, opportunities, and the preferred alternative solution classes is established.

The project should implement the following activities and tasks with applicable organization policies and procedures with respect to the MA process:

	• Prepare for Business or Mission Analysis
		a. Review identified problems and opportunities with respect to the desired goals and objectives
		b. Define the MA strategy
		c. Identify and plan for the necessary enabling systems or services
		d. Acquire access to the enabling systems to be used
	• Define the problem or opportunity space
		a. Analyze problems and opportunities in the context of trade-space factors
		b. Analyze customer complaints, problems, and opportunities
		c. Define the mission, business, or operational problem or opportunity
	• Characterize the solution space
		a. Define preliminary operational concepts and other concepts in life cycle stages
		b. Identify candidate alternative solution classes that span the potential solution space
	• Evaluate the solution space
		a. Assess each alternative solution class
		b. Select the preferred alternative solution classes
	• Manage the Business or Mission Analysis
		a. Maintain traceability of business or mission analysis
		b. Provide key information items that have been selected for baselines

## 29148-2018 8.2.2 BRS example outline

The specific requirements of the BRS should be organized in a way that stakeholders find it to aid in understating the requirements.

There is no optimal way to do this for all projects. Below is an example outline.

![image](https://user-images.githubusercontent.com/69911814/213961437-03afef2e-3363-411e-a82c-62ab84189ca1.png)

## 29148-2018 9.3 Business Requirements Specification (BRS) Content

**BRS Overview**: The project shall produce the following information content according to the project's policy and business requirements.

**Business purpose**: Describes the reason and background for which the organization is pursuing new business or changing current business in order to fit the new environment.

**Business scope**: name of business domain, define the range of business activities, describe the scope of the system being developed or changed.

**Business overview**: Describe major internal divisions and external entities of the business domain concerned and how they are interrelated. Using a diagram could be helpful here.

**Major Stakeholders**: List the major stakeholders or the classes of stakeholders and describe how the influence the organization.

**Business environment**: Define internal and external environmental factors that should be taken into consideration  understanding the new or existing business and eliciting the stakeholder requirements for the system.

**Mission, goals, and objectives**: Describe the business results to be obtained through or by the proposed system.

**Business model**: Describe methods by which the business mission is expected to be achieved.  This should be concentrated on the methods supported by the system like geographies, distribution channels, and revenue models.

**Information environment**: Describe the overall strategy for the organization level decisions on common bases for multiple information systems. Should include project portfolio, long term system plan, and database configuration.

**Business processes**: Provide description of the procedures of business activities and possible system interfaces. Each business process should be uniquely named and numbered in the structure.

**Business operational policies and rules**: Describe logical propositions applied in conducting the business processes. The policies and rules should be uniquely named and structured. Should be references in processes.

**Business operational constraints**: Describe conditions to be imposed in conducting the business process.  Could be performance or management constraint. Ex. Process shall be finished withing a day after trigger event. Every occurrence of the process should be monitored and recorded.

**Business operational modes**: Describe methods to conduct the business operations in an unsteady state, when business operations might be extremely busy.

**Business operational quality**: Define the level of quality required for the business operation.

**Business structure**: Identify and describe the structures in the business system such as departments, roles, responsibility structures, and resource sharing.

**High-level operational concept**: Describe the proposed system, including: operational policies and constraints, description of the proposed system, modes of system operation, use classes and other involved personnel, and support environment.

**High-level operational scenarios**: Describe examples of how users/operators/maintainers will interact with the system in important context of use.

**Other high-level life-cycle concepts**: Describe how the system interest is to be acquired, deployed, supported and retired.

**Project constraints**: Describe constraints to performing the project within cost and schedule.

## The Business Analysis Process: 8 Steps to Being an Effective Business Analyst

Link: https://www.bridging-the-gap.com/business-analysis-process/

These 8 steps are a structured way to be a successful Business Analyst which you can fall back on when one feels like they are off track.

![image](https://user-images.githubusercontent.com/69911814/213961645-8721d85f-c782-459f-84e8-19a6bbc4b599.png)

Step 1: Get Oriented

	• Clarify your role as the business analyst so that you are sure to create deliverables that meet stakeholder needs.
	• Determine primary stakeholders to engage in defining the project's business objective and scope, as well as any experts to be consulted early on.
	• Understanding project history so that previous work is not repeated or previous decisions are not changed.
	• Understanding the existing systems and processes so you have a clear picture of the current state that needs to change.

Step 2: Discover the Primary Business Objectives

	• Discovering expectations from your primary stakeholders, discovering the reason behind the project.
	• Reconciling conflicting expectations so that the business community begins the project with a shared understanding of business objectives.
	• Ensure the business objectives are clear and actionable to provide the project team with momentum and context.

Step 3: Define Scope

	• Defining a solution approach to determine the nature and extent of technology and business process changes to be made.
	• Draft a scope statement and review it with key business and technology stakeholders until they are ready to sign-off or buy-in to the document.
	• Confirming the business case to ensure that it still makes sense for your organization to invest in the project.

Step 4: Formulate Your Business Analysis Plan

	• Choose the most appropriate types of business analysis deliverables, given the project scope, methodology, and other key aspects of the project context.
	• Define the specific list of business analysis deliverables that will completely cover the scope of the project and identifying the stakeholders that will be a part of each deliverable.
	• Identifying the timelines for completing the business analysis deliverables.

## Research / Information Literacy

Link: https://sites.google.com/site/profvanselow/success/research

**Research**: Identifying and collecting credible, reliable information from many sources.

**Identify**:

	• When information is needed, know where to find different kinds of information
	• Use the internet to find information and evidence for research
	• Evaluate credibility
	• Separate fact from fiction
	• Use the library for research

**Collect**:

	• Think about the information and resources needed to help find a solution before researching
	• Collect information from different sources
	• Keep hypothesis in mind while collecting
	• Keep track of where all information comes from

Link: https://sites.google.com/site/profvanselow/success/information-literacy

**Information Literacy**: a set of abilities requiring individuals to recognize when information is needed and have the ability to locate, evaluate, and use effectively the needed information.

**Information Literacy (redefined)**: the set of integrated abilities encompassing the reflective discovery of information, the understanding of how information is produced and valued, and the use of information in creating new knowledge and participating ethically in communities of learning

## "Software Requirements" Weigers book Ch. 4 The Business Analyst

The business analyst is the individual who has the primary responsibility to elicit, analyze, document, and validate the needs of project stakeholders.

Synonyms for business analyst include requirements analyst, systems analyst, requirements engineer, requirements manager, application analyst, business systems analyst, IT business analyst, and simply analyst.

Business analyst's tasks include:

	• Defining business requirements
	• Planning the requirements approach
	• Identifying project stakeholders and user classes
	• Eliciting requirements
	• Analyzing requirements
	• Documenting requirements
	• Communicating requirements
	• Leading requirements validation
	• Facilitating requirements prioritization
	• Managing requirements

An effective BA combines strong communication, facilitation, and interpersonal skills with technical and business domain knowledge and the right personality for the job.

Business analyst's skills include:

	• Listening skills
	• Interviewing and questions skills
	• Thinking on your feet
	• Analytical skills
	• Systems thinking skills
	• Learning skills
	• Facilitation skills
	• Leadership skills
	• Observational skills
	• Communication skills
	• Organizational skills
	• Modeling skills
	• Interpersonal skills
	• Creativity

There are multiple types of roles which can eventually become BA's like project managers, a subject matter expert, a tester, a former user, and even a rookie who is new to the field.

Some agile approaches have a key team member called the product owner. This person might persorm some of the traditional business analysis activities as well as providing the product vision, communicating constraints, prioritizing the product backlog of remaining work, and making the ultimate decisions
about the product.

## "Software Requirements" Weigers book Ch. 5 Establishing the Business Requirements

**Business requirements**: a set of information that, in the aggregate, describes a need that leads to one or more projects to deliver a solution and the desired ultimate business outcomes. Business opportunities, business objectives, success metrics, and a vision statement make up the business requirements.

**Product vision**: describes the ultimate product that will achieve the business objectives. Where we are hoping to go eventually.

**Project scope**: identifies what portion of the ultimate product vision the current project or development iteration will address. Ensures that we are all talking about the same thing.

A BA can surface potential areas of conflict and differing assumptions, flagging confliction g business objectives, noting when requested features don’t achieve those objectives, and facilitating conflict resolution, especially when stakeholder objectives do not line up.

**Vision and Scope Document**: collects the business requirements into a single deliverable that sets the stage for the subsequent development work.
The owner of the vision and scope document is the project’s executive sponsor, funding authority, or someone in a similar role.

Vision and Scope Document only defines the scope at a high level; the scope details are represented by each release baseline that the team defines. Major new projects should have both a complete vision and scope document and an SRS

**Constraint**: a limiting facto within which the project manager must operate.

**Context Diagram**: an illustration of the boundary and connections between the system you're developing and everything else in the universe.
Ex:

![image](https://user-images.githubusercontent.com/69911814/213962004-ed2f2126-6d8e-4b41-bd49-4b8933939be2.png)

**Ecosystem map**: shows all of the systems related to the system of interest that interact with one another and the nature of those interactions.
Ex:

![image](https://user-images.githubusercontent.com/69911814/213962047-73f67d2d-5ef2-46f7-80f3-d61787e95ed9.png)

**Feature tree**: a visual depiction of the product's features organized in logical groups, hierarchically subdividing each feature into further levels of detail.
Ex: 

![image](https://user-images.githubusercontent.com/69911814/213962094-f421952c-07ad-4223-b203-cec19a04c953.png)

**Event list**: identifies external events that could trigger behavior in the system.

In agile projects, managing the scope is slightly different and is usually done before iterations continuously throughout the project cycle.



# My Business Analysis

To prepare to create the Business Requirements Specification (BRS) I first talked to my sponsor to understand what the current business system is the resources and capabilities of the current business. I first identified the business purpose and major stakeholders. I also learned about the current environment and goals of the company. Lastly, I was able to get access to current enabling technologies including the website and social media accounts used to see more of the current system and perhaps determine a solution space. I also researched similar businesses to see what they have done to find a potential solution option.