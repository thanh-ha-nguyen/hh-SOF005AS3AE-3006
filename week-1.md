# Week 1 Exercises

## Exercise 1: Scrum Team

1.  **Product Owner:** Responsible for defining and prioritizing the features (user stories) for the software.
2.  **Development Team:** Responsible for building the software based on the product owner’s priorities.
3.  **Scrum Master:** Facilitates the Scrum process, removes impediments, and ensures the team follows Scrum principles.

## Exercise 2: Scrum Events

1.  **Sprint:** A short, time-boxed period (typically 2 weeks) during which the team works to complete a set of tasks.
2.  **Sprint Planning:**  At the start of the sprint, the team plans what tasks to complete.
3.  **Daily Scrum:** A short (15-minute) daily meeting where the team members share progress, plans, and any impediments.
4.  **Sprint Review:** At the end of the sprint, the team demonstrates the completed work to stakeholders and gathers feedback.
5.  **Sprint Retrospective:** After the Sprint Review, the team reflects on the sprint, identifying what went well and what could be improved.

## Exercise 3: Scrum Artifacts

1.  **Product Backlog:** An ordered list of all the features (user stories) that the team could potentially implement in the product.
2.  **Sprint Backlog:** A subset of the Product Backlog that the team commits to completing during the current sprint.
3.  **Difference:** The Product Backlog is a long-term list, while the Sprint Backlog is a short-term plan for a single sprint.

## Exercise 4: Transparency in Agile

*   **Transparency:** Means making information readily available to everyone involved in the project.
*   **Examples:**
    *   The Product Backlog is visible to everyone.
    *   Sprint goals and progress are openly discussed.

## Exercise 5: Inspection & Adaptation

*   **Inspection:** Regularly reviewing the work and processes to identify potential issues.
*   **Adaptation:** Making changes to the plan or approach based on the inspection results.

## Exercise 6: Agile Principles - Change Response

*   Agile embraces change because it acknowledges that requirements often evolve during development.
*   The iterative approach allows for continuous feedback and adaptation, minimizing the impact of changes.

## Exercise 7: Stakeholder vs. Developer Roles

*   **Stakeholder:** Represents the needs and interests of the end-users.
*   **Developer:** Responsible for writing the code that implements the features.

## Exercise 8: Comparing Agile and Waterfall

*   **Agile:**  Iterative, flexible, and customer-focused.  It’s better suited for projects with evolving requirements.
*   **Waterfall:** Sequential, rigid, and plan-driven. It’s better suited for projects with well-defined requirements that are unlikely to change.

## Exercise 9: Scrum Quiz

**1.  True or False: The Product Owner decides what the entire development team should be doing.**

**Answer:** **False.** The Product Owner prioritizes the work from the Product Backlog, guiding the team but not dictating their actions.

**2.  True or False: The Sprint Review is held before the Sprint Retrospective.**

**Answer:** **False.** The Sprint Review happens *after* the Sprint Retrospective.

**3.  True or False: The Scrum Master’s primary role is to manage the team’s workload.**

**Answer:** **False.** The Scrum Master facilitates the process, removes impediments, and ensures the team follows Scrum principles, not to manage workload.

**4.  True or False: The Definition of Done ensures that a user story is complete and ready for release.**

**Answer:** **True.**

**5. True or False: Developers solely focus on writing code during a Sprint.**

**Answer:** **False.** Developers participate in planning, collaboration, and potentially other aspects of the Sprint.

**6. True or False: Transparency in Scrum means making information readily available to everyone involved in the project.**

**Answer:** **True**

**7. True or False: The Sprint Backlog should only contain the tasks that are guaranteed to be completed.**

**Answer:** **False** - The Sprint Backlog is a *commitment* to complete, but the team can adjust it if needed during the sprint.

**8. True or False: The Sprint Retrospective is a chance for the team to reflect on the past Sprint and identify areas for improvement.**

**Answer:** **True**

## Exercise 10: Analysis of User Stories

Here's an analysis of the provided user stories, addressing why they are problematic based on the INVEST criteria (Independent, Negotiable, Valuable, Estimable, Small, Testable) and general user story guidelines:

*   **"As a developer, I want to implement the blog editor component using an editor library, so that it is easier to implement new editor features"**
    *   **Problem:**  This is a *task*, not a user story. It focuses on *how* to implement something, not *why*. It's also not user-centric.  It violates the INVEST principle of being Valuable – to whom? The value isn't clear. It's difficult to estimate the effort, as it depends on the specific library and implementation details.
    *   **Improved Version:** "As a content creator, I want a rich text editor so that I can easily create and format blog posts." (Focuses on the value to the user.)

*   **"As a content creator, I want to be able to write a blog post with text, images, videos, and interactive code samples so that I can create rich content for my readers"**
    *   **Problem:** This is a large, complex user story. It's difficult to estimate and likely too much work for a single sprint. Violates "Small".  Could be broken down.
    *   **Improved Version:**  "As a content creator, I want to be able to embed images in blog posts so that I can make them more visually appealing.” (Smaller, testable chunk)  Another improved version: “As a content creator, I want to be able to embed videos in blog posts so that I can make them more engaging.”

*   **"As a content creator, I want my blog’s layout to have a modern look so that I can write visually pleasing blog posts"**
    *   **Problem:**  Vague and subjective. "Modern look" is not a concrete requirement. Difficult to test and estimate. The *why* is a personal preference, not a business value.
    *   **Improved Version:** “As a content creator, I want the blog to adhere to a predefined style guide so that the blog looks professional and consistent.” (Focuses on a specific, measurable goal.)

*   **"Write comment for blog post"**
    *   **Problem:** Not a user story at all.  It’s a task/instruction.  Missing the "As a...I want...so that..." structure. Missing a user persona.
    *   **Improved Version:** “As a reader, I want to be able to leave a comment on a blog post so that I can share my thoughts and engage in a discussion.”

## Exercise 11: Improving User Stories

Here's how I would improve the given user stories:

*   **“As a developer, I want to store the user’s email in the user database table’s email column, so that I can send notifications about new blog posts”**
    *   **Problem:**  Again, this is a developer task, not a user story. The 'so that' clause explains a developer's need, not a user's.
    *   **Improved Version:**  "As a user, I want to receive email notifications about new blog posts so that I can stay informed about the topics I'm interested in." (Focuses on the *user’s* benefit.)

*   **“Add blog post to favorites list”**
    *   **Problem:**  Missing the "As a...I want...so that..." structure and a user persona.
    *   **Improved Version:** “As a reader, I want to be able to add a blog post to a favorites list so that I can easily find it again later.”

*   **“As a user, I want to be able to sign in using username and password, Google, Facebook and GitHub so that I can authenticate”**
    *   **Problem:** A bit too large.  Signing in via multiple providers is a complex task. It may be better to break it down.
    *   **Improved Version 1:** “As a user, I want to be able to sign in using a username and password so that I can access personalized features.”
    *   **Improved Version 2:** “As a user, I want to be able to sign in using Google so that I can quickly access the blog with my existing Google account.” (And so on for Facebook and GitHub - each as a separate user story)

*   **“As a user, I want to be able to customize my profile in different ways so that I can share information about myself”**
    *   **Problem:** "Customize my profile in different ways" is too vague.
    *   **Improved Version:** “As a user, I want to be able to add a profile picture so that I can personalize my profile and be easily recognized by others.” (Smaller, more specific enhancement)

## Exercise 12: User Stories (Assuming a Blog Platform Project)

Let's assume the project is a simple blog platform.

**User Personas:**

*   Content Creator (Author/Blogger)
*   Reader/Subscriber
*   Administrator (Site Owner)

**User Stories:**

1.  **As a Content Creator, I want to be able to create a new blog post with a title, content, and publication date so that I can share my thoughts and ideas with the world.**
2.  **As a Reader, I want to be able to search for blog posts by keyword so that I can quickly find content that interests me.**
3.  **As a Reader, I want to be able to subscribe to a blog so that I can receive notifications when new posts are published.**
4.  **As a Content Creator, I want to be able to categorize my blog posts so that readers can easily find related content.**
5.  **As an Administrator, I want to be able to manage user accounts so that I can control access to the blog platform.**
6.  **As a Reader, I want to be able to share a blog post on social media so that I can spread the word about the content.**

## Exercise 13: Prioritizing User Stories

Here's a prioritized list of the user stories from Exercise 12, along with justifications:

1.  **As a Content Creator, I want to be able to create a new blog post with a title, content, and publication date so that I can share my thoughts and ideas with the world.** 
    (High Priority - Core functionality; everything else depends on this)
2.  **As a Reader, I want to be able to search for blog posts by keyword so that I can quickly find content that interests me.** 
    (High Priority - Improves user experience and content discoverability)
3.  **As a Content Creator, I want to be able to categorize my blog posts so that readers can easily find related content.** 
    (Medium Priority - Enhances organization and navigability)
4.  **As a Reader, I want to be able to subscribe to a blog so that I can receive notifications when new posts are published.** 
    (Medium Priority -  Increases user engagement and retention)
5.  **As a Reader, I want to be able to share a blog post on social media so that I can spread the word about the content.** 
    (Low Priority - Supports marketing/growth, but not essential for core functionality)
6.  **As an Administrator, I want to be able to manage user accounts so that I can control access to the blog platform.** 
    (Low Priority - Important for security and scalability, but can be addressed later)

**Dependencies:** Creating a blog post (story 1) is a fundamental dependency for categorization (story 3).  Without the ability to create posts, categories are meaningless. The search functionality (story 2) is also important early on.  The admin functions (story 6) can be deferred as they are less critical for initial user adoption.
