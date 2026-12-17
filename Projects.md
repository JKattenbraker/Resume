# Welcome to my Project Repository
Thank you for visiting my GitHub projects. Here you will find projects that I have created in my personal and professional time as both an IT and coding professional. If you have any thoughts, comments, or questions regarding anything you see here, please feel free to reach out to me at jasonkattenbraker@gmail.com.

## Projects
In this document, you will see several links leading to live projects for the company First to the Finish which were completely designed and created by me. 

These projects are considered property of First to the Finish Inc., so I am not able to give direct view acccess to the code behind the projects.

# Welcome to My Project Repository

Thank you for visiting my project portfolio. Here you will find software applications and technical solutions that I have designed and developed throughout my personal and professional experience as a software developer and IT systems administrator.

My projects focus on solving real-world problems through software development, systems integration, business process automation, and maintainable application design.

If you have any questions, comments, or feedback regarding my projects, please feel free to contact me at jasonkattenbraker@gmail.com.

## Personal Software Development Projects

### 1. [AeroPlan — Aviation Planning Software](https://github.com/JKattenbraker/AeroPlan)

**Project Status:** Active Development

**Technologies:** C#, .NET 10, ASP.NET Core, Entity Framework Core, SQL Server, JavaScript, HTML, CSS, Git, and xUnit.

AeroPlan is an independent software development project focused on building a structured aviation planning application while expanding my hands-on experience with modern software engineering technologies, development practices, and application architecture.

#### Project Overview and Goals

- Develop a maintainable and extensible aviation planning application.
- Implement a layered architecture separating business logic, infrastructure, and application interfaces.
- Develop RESTful APIs for communication between application components.
- Implement relational database integration using SQL Server and Entity Framework Core.
- Establish unit and integration testing infrastructure.
- Utilize Git version control, feature branching, and GitHub issue tracking.
- Apply iterative development practices throughout the software development lifecycle.
- Expand practical experience with C# and the .NET ecosystem.

#### Application Architecture

The solution is organized into five primary projects:

| Project | Purpose |
| --- | --- |
| AeroPlan.Core | Domain models and core business logic |
| AeroPlan.Infrastructure | Database access and infrastructure |
| AeroPlan.API | REST API and application interfaces |
| AeroPlan.UnitTests | Unit testing |
| AeroPlan.IntegrationTests | Integration testing |

#### Development Practices

- Layered software architecture
- Separation of concerns
- RESTful API development
- Relational database integration
- Version control and feature branching
- Issue-based development
- Software testing infrastructure
- Technical documentation

#### Source Code

The source code is available for review in the dedicated project repository. AeroPlan is under active development, with additional functionality, testing, and documentation planned.

[View AeroPlan GitHub Repository](https://github.com/JKattenbraker/AeroPlan)

---

## Professional Software Development Projects

### First to the Finish, Inc.

The following projects are live production applications that I independently designed, developed, implemented, and maintained during my employment at First to the Finish.

These applications demonstrate practical experience in customer-facing software development, business process automation, API integration, production software maintenance, and requirements-driven development.

The source code for these projects is proprietary to First to the Finish, Inc. and is not publicly available. However, links to the live applications are provided below for demonstration purposes.



### 2. [Team Artwork Generator](https://firsttothefinish.com/pages/art-generator "Art Generator")
This project was coded using the following languages: JavaScript, Shopify Liquid, CSS5, and HTML5. It was designed completely web-based, so no external system would need to be running to reduce cost on the company due to limitations in budget. Implemented in early 2026.

#### Project Overview and Goals
- Produce customized art designs for each customer based on a few of their personal details (Name, Mascot, Team Abbreviation, Logo, and Colors).
- Reduce the workload on the Graphics Department to ensure more efficient timeframes.
- Provide more consistent designs for customers to choose from.
- Provide color options based on core colors (chosen by customer) so designs are production ready.
- Provide art options for each core sport. (Currently ready for Track & Field, Cross Country, and Football)

#### How It Works
- Customer or Employee can enter key details based on the criteria needed (Name, Mascot, Team Abbreviation, Logo, and Colors).
- (Optional) Users can then apply filters based on sports to ensure faster load times and more-focused art options.
- User generates art using the Generate Art button.
- Wait for the designs to load.
- Each design is download ready and has options to see how each color would look on each color garment.

#### Project Cost
- Cost per use: $0.00
- External Cost: $0.00
- Hosting Cost: $0.00 (Built into cost of a hosted Shopify site)

#### Project Results Since Launch
- 3 active sport designs ready.
- 100+ designs created and used in past and dozens in use for active team stores.
- Improved timeframe for creation of team stores. (no longer waiting on Graphics department to create designs)


### 3. [Team Tent Designer](https://firsttothefinish.com/pages/tent-builder "Tent Builder")
This project was coded using the following languages: JavaScript, Shopify Liquid, CSS5, and HTML5. External APIs are made for emailing, pdf storage, and order readiness. Implemented in Fall of 2024 with dozens of fixes and feature updates. 

#### Project Overview and Goals
- Create an easy-to-use tent designer to increase speed in order creation.
- Create a way for sales representatives to design tents for prospective customers.
- Produce faster and easy to replicate designs for the Graphics Department to speed up art proof timelines.
- Provide the customers a way to see how many options they have to choose from for tent creations.
- Ensure true flexibility in design creation for the sales representatives and customers.
- Allow customers to design and order custom tents directly off the website.
  
#### How It Works
- User starts at Tent Setup Options (click this button to edit your tent options)
  - Here you choose your tent size, frame type, and if walls are included.
  - Price is clearly displayed to ensure proper cost of the product.
  - After changes have been made, make sure to press the save changes button.
- User starts design at the Front Peak of the tent.
- User then chooses a color, can be any of the default swatches or a full-custom color option using a color chart.
- (Optional) User then adds text to the current location.
  - Text can be rotated, resized, and moved to fit wherever you need it to.
  - Text font, color, and an outline can also be adjusted to match needs of the user.
  - Text can be removed by deleting the text in the input field or by selecting the text and using the delete key.
- (Optional) User then adds art to the tent by uploading any image file (svg, jpeg, jpg, png, etc.)
  - Art can be rotated, resized, or moved to fit wherever you need it to.
  - Multiple images can be added at the same time.
  - Images can be reordered for layering purposes by dragging and dropping in the art-preview section.
  - Images can be given a default size option by using the dropdown below each image in the art-preview section.
  - Images can be removed using the art-preview section or by selecting the image and using the delete key.
- (Optional) Users can add notes to artist for this given section
- Hit the next key or select the next location to continue designing.
- Repeat the steps above for each section
- After all designing is finished, hit preview to get a full overview of the designed product.
- If edits need to be made, you can go back to editing and make adjustments.
- When editing is complete, fill out the customer information and press submit.
  - This does not mean an order has been placed but allows the sales representatives to get in contact with you for further leads.
  - This does send an email to the user and to the customer service team for lead purposes.
  - The design is then added to the cart and ready for order if you choose to purchase it immeditately.


#### Project Cost
- Cost per use: $0.00001
- PDF Storage Cost: $0.00001 per file stored
- Email Cost: $0.00 up to 10000 emails a month free, $0.0002 per GB data used after
- Hosting Cost: $0.00 (Built into cost of a hosted Shopify site)

#### Project Results Since Launch
- Thousands of designs made by employees.
- Hundreds of designs made by customers.
- Improved tent design workflow by 61%. (Graphics department only needs to handle designs for ready-to-place orders now)
- Improved tent leads to order conversion by 117%. (Number of tents sold prior years to years since implementation)

### 4. [Track & Cross-Country Uniform Designer](https://firsttothefinish.com/pages/track-xc-singlet-builder "Track and XC Builder")
This project was coded using the following languages: JavaScript, Shopify Liquid, CSS5, and HTML5. External APIs are made for emailing, pdf storage, and order readiness. Implemented in Winter of 2024 with dozens of fixes and feature updates since launch. 

#### Project Overview and Goals
- Create an easy-to-use track & cross-country uniform designer to increase speed in order creation.
- Create a way for sales representatives to design uniforms for prospective customers.
- Produce faster and easy to replicate designs for the Graphics Department to speed up art proof timelines.
- Provide the customers a way to see how many options they have to choose from for uniform creations with several template designs.
- Ensure true flexibility in design creation for the sales representatives and customers.
- Allow customers to design and order custom uniforms directly off the website.
  
#### How It Works
- User starts at Singlet Setup Options (click this button to edit your singlet options)
  - Here you choose your Singlet Type, Gender, and Style.
  - Price is clearly displayed to ensure proper cost of the product.
  - After changes have been made, make sure to press the save changes button.
- User starts the design at the Color and Template of the Singlet. (Design Tab)
- User then chooses a color for the front, back, and trim of the singlet.
  - Color can be any of the default swatches or a full-custom color option using a color chart. (Chart is based on current limitations of the singlet manufacturer.)
- (Optional) User can choose from several default templates by clicking the square that says "Full Custom".
  - Colors shown are a reflection of the template colors below.
  - Adjust the template colors to see how your design will look before selection.
  - Choose full custom if you want full control over your design.
- (Optional) User then goes to the text/art tab.
  - Text can be rotated, resized, and moved to fit wherever you need it to.
  - Text font, color, effect, and an outline can also be adjusted to match needs of the user.
  - Text can be removed by deleting the text in the input field or by selecting the text and using the delete key.
- (Optional) User then adds art to the uniform by uploading any image file (svg, jpeg, jpg, png, etc.)
  - Art can be rotated, resized, or moved to fit wherever you need it to.
  - Multiple images can be added at the same time.
  - Images can be reordered for layering purposes by dragging and dropping in the art-preview section.
  - Images can be given a default size option by using the dropdown below each image in the art-preview section.
  - Images can be removed using the art-preview section or by selecting the image and using the delete key.
- (Optional) Users can add notes to artist for this given section
- Hit the next button and repeat the steps above for the back.
- (Optional) Next, the user can add sizing for their design. This is used for adding products to the cart and for giving an accurate quote.
- Hit next again. if edits need to be made, you can go back to editing and make adjustments.
- When editing is complete, fill out the customer information and press submit.
  - This does not mean an order has been placed but allows the sales representatives to get in contact with you for further leads.
  - This does send an email to the user and to the customer service team for lead purposes.
  - The design is then added to the cart and ready for order if you choose to purchase it immeditately.


#### Project Cost
- Cost per use: $0.00001
- PDF Storage Cost: $0.00001 per file stored
- Email Cost: $0.00 up to 10000 emails a month free, $0.0002 per GB data used after
- Hosting Cost: $0.00 (Built into cost of a hosted Shopify site)

#### Project Results Since Launch
- Thousands of designs made by employees.
- Hundreds of designs made by customers.
- Improved design workflow by 42%. (Graphics department only needs to handle designs for ready-to-place orders now)
- Improved uniform leads to order conversion by 67%. (Number of uniforms orders prior years to years since implementation)

### 5. [Football Uniform Designer](https://firsttothefinish.com/pages/football-jersey-builder "Football Builder")
This project was coded using the following languages: JavaScript, Shopify Liquid, CSS5, and HTML5. External APIs are made for emailing, pdf storage, and order readiness. Implemented in Winter of 2025-2026 with dozens of fixes and feature updates since launch. 

#### Project Overview and Goals
- Create an easy-to-use football uniform designer to increase speed in order creation.
- Create a way for sales representatives to design uniforms for prospective customers.
- Produce faster and easy to replicate designs for the Graphics Department to speed up art proof timelines.
- Provide the customers a way to see how many options they have to choose from for uniform creations with several template designs.
- Ensure true flexibility in design creation for the sales representatives and customers.
- Allow customers to design and order custom uniforms directly off the website.
  
#### How It Works
- User starts at Jersey Setup Options (click this button to edit your jersey options)
  - Here you choose your Singlet Type, Gender, and Style.
  - Price is clearly displayed to ensure proper cost of the product.
  - After changes have been made, make sure to press the save changes button.
- User starts the design at the Color and Template of the Jersey. (Design Tab)
- User then chooses a color for the jersey, shoulders, sleeves, sides, cuffs, and collar of the jersey.
  - Color can be any of the default swatches or a full-custom color option using a color chart. (Chart is based on current limitations of the singlet manufacturer.)
- (Optional) User can choose from several default templates by clicking the square that says "Full Custom".
  - Colors shown are a reflection of the template colors below.
  - Adjust the template colors to see how your design will look before selection.
  - Choose full custom if you want full control over your design.
- User then goes to the text/art tab.
  - User must add numbers to the jersey. (This is just a placeholder; users will add numbers when doing the sizing)
  - Text can be added but is in a fixed location and sized to fit. 
  - Text and numbers font, color, and an outline can also be adjusted to match needs of the user.
  - Text can be removed by deleting the text in the input field.
- (Optional) User then adds art to the emblem of the jersey by uploading any image file (svg, jpeg, jpg, png, etc.)
  - Art is in a fixed location and size.
  - Images can be removed using the art-preview section.
- (Optional) Users can add notes to artist for this given section
- Hit the next button and repeat the steps above for the back, shoulders, and sleeves.
- (Optional) Next, the user can add sizing and numbers for their design. This is used for adding products to the cart and for giving an accurate quote.
- Hit next again. if edits need to be made, you can go back to editing and make adjustments.
- When editing is complete, fill out the customer information and press submit.
  - This does not mean an order has been placed but allows the sales representatives to get in contact with you for further leads.
  - This does send an email to the user and to the customer service team for lead purposes.
  - The design is then added to the cart and ready for order if you choose to purchase it immeditately.


#### Project Cost
- Cost per use: $0.00001
- PDF Storage Cost: $0.00001 per file stored
- Email Cost: $0.00 up to 10000 emails a month free, $0.0002 per GB data used after
- Hosting Cost: $0.00 (Built into cost of a hosted Shopify site)

#### Project Results Since Launch
- Hundreds of designs made by employees.
- Dozens of designs made by customers.
- Improved design workflow by 38%. (Graphics department only needs to handle designs for ready-to-place orders now, still lots of art proofs)
- Improved uniform leads to order conversion by 29%. (Number of uniforms orders prior years to years since implementation)
