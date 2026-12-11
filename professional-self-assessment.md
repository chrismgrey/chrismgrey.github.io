---
---

[Back to ePortfolio](./)

# Professional Self-Assessment

## Introduction and Background

When I started the Computer Science program at Southern New Hampshire University in July 2024, my main goal was to advance my career and expand my understanding of technology. Having approximately 10 years of experience working in IT, I already had a fairly strong technical background, but I wanted to better understand how the systems and applications I worked with were actually designed and developed. I was initially interested in pursuing software engineering or development, and while those are still areas that interest me, completing the program has also opened my eyes to other opportunities within the technology field.

I'm currently a Systems Engineer working in healthcare IT, where my responsibilities involve troubleshooting, maintaining, and implementing technology across different client environments. One of the biggest changes I've noticed throughout my education is that I have a better understanding of what is happening behind the scenes. Rather than just knowing how to troubleshoot an application or system, I can now better understand the architecture, programming logic, databases, and security considerations that contribute to how it functions.

Throughout my time at SNHU, I've maintained a 4.0 GPA, earned six President's List recognitions, and completed coursework towards my Bachelor of Science in Computer Science with a concentration in Software Engineering. I've also earned my CompTIA A+ and Network+ certifications. Balancing full-time school with full-time employment, frequent overtime, and personal responsibilities has definitely been challenging, but it has also shown me what I'm capable of when I commit to something.

## Collaboration and Communication

Working in IT has taught me that technical knowledge is only part of what makes someone effective in this field. Being able to work with others, communicate clearly, and understand the needs of the people relying on a system is just as important.

In my current position, I regularly work with other engineers, software vendors, account and project managers, and clients to troubleshoot issues and complete projects. For example, during a recent server storage expansion, I handled the onsite hardware work while another engineer remotely expanded the available storage using the server's IPMI interface. This allowed me to focus on the client's remaining onsite requirements. Projects like this require communication between everyone involved so that each person understands what has been completed, what still needs attention, and how the work may impact the client.

I also have to consider who I'm communicating with. The technical information I provide to another engineer is usually much more detailed than what I would provide to a client. A client may primarily want to understand why something isn't working, how it affects their business, and what we're doing to resolve it. Another engineer may need detailed troubleshooting steps, system information, and test results to continue working on the issue. Learning to adjust my communication based on the audience has been an important part of my professional development.

CS-250: Software Development Lifecycle helped me to better understand how these same skills apply to software development. During the course, I worked through several Scrum roles, including Developer, Tester, and Product Owner, as part of a simulated software development project. I created user stories, prioritized backlog items, developed test cases, and practiced communicating with stakeholders to clarify requirements. Before taking this course, I wasn't familiar with Agile or Scrum, even though I frequently saw them mentioned in job postings. Completing the course gave me a better understanding of how development teams work together and more confidence in pursuing positions where those skills are expected.

## Data Structures and Algorithms

CS-300: Data Structures and Algorithms was a course that helped me understand why the way a program is designed can be just as important as whether it works. For my projects in this course, I designed and developed an academic advising application in C++ that allowed users to retrieve course information and prerequisites.

Before developing this application, I compared vectors, hash tables, and binary search trees using Big O notation to evaluate their efficiency. I ultimately selected a hash table because it provided efficient course lookups, even though it required additional memory and a separate sorting process to display courses in order. I then implemented the solution using C++, incorporating file processing, sorting, input validation, and error handling.

This project helped me understand that there isn't always one correct solution to a problem. Different approaches have advantages and disadvantages, and the requirements of the application should influence which approach is selected. I think this applies to my work in IT as well, where the best technical solution often depends on factors such as performance, cost, reliability, maintainability, and the client's needs.

## Software Engineering and Databases

Throughout the Computer Science program, I've gained experience working with several programming languages, development tools, and application architectures. I've also developed a better understanding of how important testing, documentation, and maintainability are when developing software.

In CS-320: Software Testing, Automation, and Quality Assurance, I developed automated JUnit tests for Contact, Task, and Appointment services written in Java. Each service exceeded the required 80% instruction coverage, with coverage results ranging from 87.2% to 87.4%. Rather than only testing whether valid operations worked, I also tested invalid inputs, boundary conditions, and expected exceptions. Hambling et al. (2019) discuss the importance of identifying defects early in development, when they are generally easier to correct. This course helped reinforce that approach and influenced how I handled testing throughout my later coursework.

My experience with databases expanded significantly during CS-340: Client/Server Development. I developed a reusable Python CRUD module that communicated with MongoDB and later integrated that module into an interactive dashboard for a simulated search-and-rescue organization. The dashboard allowed users to filter animal shelter records based on specific rescue requirements and review the results through an interactive table, breed distribution chart, and geolocation map.

Before this course, I had limited experience working with MongoDB. Developing the dashboard helped me better understand how databases, application logic, and user interfaces work together to meet business requirements.

I've continued building on these concepts in CS-465: Full Stack Development I, where I've been developing a travel application using MongoDB, Express, Angular, and Node.js. This project has given me experience with REST APIs, server-side application development, database integration, and developing an administrative interface using Angular. Working with both the frontend and backend of an application has helped me better understand how the individual components of a system communicate with one another.

## Security Mindset

One of my favorite courses throughout the Computer Science program was CS-405: Secure Coding. Working in healthcare IT, security is already a significant part of my professional responsibilities. I regularly encounter areas such as user permissions, authentication, endpoint protection, and network security. However, this course helped me look at security from a software development perspective rather than primarily from an infrastructure perspective.

For one of my projects, I developed a secure development policy for a simulated organization called Green Pace. The policy included ten C/C++ coding standards based on SEI CERT guidance (Software Engineering Institute, 2017), along with risk assessments, compliant and noncompliant code examples, and recommendations for automated vulnerability detection. I also developed policies covering encryption, authentication, authorization, and accounting.

For the second project, I used Visual Studio's C++ Unit Test Framework to test a function designed to prevent signed integer overflow and underflow. All six unit tests passed, including tests for normal calculations, boundary values, and unsafe operations. I also gained experience using Visual Studio's static analysis tools and Cppcheck to identify potential problems within C++ source code.

Something that stood out to me was that the two static analysis tools didn't necessarily identify the same issues. This reinforced the importance of defense in depth and not relying on a single tool or security measure to identify every potential vulnerability.

I think one of my biggest takeaways from this course was that security should be considered from the beginning of development rather than added after an application has already been built. This is something I plan to carry forward in both my professional work and any future software development projects.

## Professional Goals and Values

Although I'm still undecided on exactly which direction I'd like to take my career, completing this degree has given me more options and a better understanding of the skills needed for different positions. I'm still interested in software engineering, but I've also started considering more advanced engineering roles, including systems architecture and solutions architecture.

Given my existing IT experience and growing interest in cybersecurity, I plan to pursue my CompTIA Security+ certification next. I'm also considering Microsoft Azure and possibly Fortinet certifications, depending on where my career takes me. I've thought about pursuing a master's degree, but for now, I'd like to focus on advancing my career and continuing my professional development through industry certifications.

One of the professional values I've developed throughout this program is the importance of taking responsibility for the quality of my work. Whether I'm making changes to a client's server or developing an application, I believe it's important to document what was done, verify that everything works as expected, consider potential risks, and be willing to make improvements based on feedback.

## Introduction to My ePortfolio

For my Computer Science capstone, I selected a Raspberry Pi thermostat project that I originally developed in CS-350: Emerging Systems Architectures and Technologies. I chose this artifact because it combines software development with physical hardware and gave me the opportunity to demonstrate several different areas of computer science within a single project.

I began by conducting a code review of the original Python application to explain its functionality, identify areas for improvement, and establish a plan for each of the three enhancements.

The first enhancement focused on software design and engineering. I separated the thermostat's control logic from its hardware components, introduced a simulation environment, and implemented automated testing. These changes made the application easier to maintain and allowed its functionality to be tested without requiring access to the physical Raspberry Pi hardware.

The second enhancement focused on algorithms and data structures. I introduced a temperature history queue, rolling average calculations, abnormal temperature reading detection, and more efficient sensor polling. I also added setpoint validation to improve the reliability of the thermostat's control logic.

The third enhancement focused on databases. I integrated SQLite to allow the thermostat to store historical temperature readings, operating modes, setpoints, and state changes. I incorporated parameterized SQL queries, input validation, and error handling to address potential security and reliability concerns. I also verified that historical information remained available after restarting the simulation.

Following the final enhancement, all 47 automated tests passed. This gave me confidence that the new functionality was working as expected while preserving the existing functionality of the application.

Together, these enhancements demonstrate how I've applied concepts learned throughout the Computer Science program to improve an existing application. Rather than developing three unrelated artifacts, I wanted my ePortfolio to show how a single project could be evaluated and improved over time through better software design, more efficient algorithms, database integration, testing, and security practices. Developing this ePortfolio has also given me a way to demonstrate my technical abilities to potential employers rather than relying solely on my degree, certifications, and professional experience.

The following sections of my ePortfolio include my original artifact, code review, enhanced source code, and accompanying narratives explaining my design decisions and the skills demonstrated through each enhancement.

## References

Hambling, B., Morgan, P., Samaroo, A., Thompson, G., & Williams, P. (2019). *Software testing: An ISTQB-BCS certified tester foundation guide* (4th ed.). BCS Learning & Development Limited. [https://ebookcentral.proquest.com/lib/snhu-ebooks/detail.action?docID=5837074](https://ebookcentral.proquest.com/lib/snhu-ebooks/detail.action?docID=5837074)

Software Engineering Institute. (2017, March 14). *SEI CERT C and C++ coding standards*. Carnegie Mellon University. [https://www.sei.cmu.edu/library/sei-cert-c-and-c-coding-standards/](https://www.sei.cmu.edu/library/sei-cert-c-and-c-coding-standards/)

---

[Download Professional Self-Assessment (Word document)](./Professional%20Self%20Assessment.docx)

[Back to ePortfolio](./)
