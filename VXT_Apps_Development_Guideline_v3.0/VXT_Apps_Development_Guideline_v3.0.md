# **Development Guide**

For PIRS Developers & Solution Partners

November 2024 | V3.0

# **Index**

| 01 | Welcome to Samsung VXT CMS PIRS Application<br>Development |                                                  | 6  |
|----|------------------------------------------------------------|--------------------------------------------------|----|
|    | 1.1                                                        | What is Samsung VXT CMS?                         | 6  |
|    | 1.2                                                        | What is Samsung VXT Canvas?                      | 7  |
|    | 1.3                                                        | What is Samsung VXT Player?                      | 8  |
| 02 | Becoming a B2B VXT Partner                                 |                                                  | 9  |
|    | 2.1                                                        | Who is a B2B VXT Partner?                        | 9  |
|    | 2.2                                                        | How to Qualify as a B2B VXT Partner?             | 9  |
|    | 2.3                                                        | How to Enroll as a B2B VXT Partner?              | 10 |
|    | 2.4                                                        | What Information to Share with Samsung?          | 11 |
|    | 2.5                                                        | What Happens Next After a Successful Enrollment? | 11 |
| 03 | Understanding Key VXT Concepts                             |                                                  | 12 |
|    | 3.1                                                        | VXT Canvas                                       | 12 |
|    |                                                            | 3.1.1 Accessing VXT Canvas                       | 12 |
|    |                                                            | 3.1.2 Canvas Features                            | 13 |
|    | 3.2                                                        | VXT Menu                                         | 14 |
|    |                                                            | 3.2.1 Exploring the VXT Menu                     | 14 |
|    | 3.3                                                        | VXT Sidebar                                      | 14 |
|    |                                                            | 3.3.1 Templates                                  | 15 |
|    |                                                            | 3.3.2 Art                                        | 15 |
|    |                                                            | 3.3.3 Widgets                                    | 16 |
|    |                                                            | 3.3.4 Media                                      | 16 |
|    |                                                            | 3.3.5 Text                                       | 17 |
|    |                                                            | 3.3.6 Shapes                                     | 17 |
|    |                                                            | 3.3.7 Library                                    | 17 |
|    |                                                            | 3.3.8 Apps                                       | 18 |
|    | 3.4                                                        | VXT Property Panel                               | 19 |
|    | 3.5                                                        | VXT PIRS Application                             | 20 |
|    | 3.6                                                        | VXT Extension                                    | 21 |
|    |                                                            | 3.6.1 Purpose and Functionality                  | 21 |
|    | 3.6.2                                                      | UI Overview                                      | 22 |
|    | 3.6.3                                                      | UI Deep Dive                                     | 23 |
|    | 3.7                                                        | VXT Widget                                       | 25 |
|    | 3.8                                                        | VXT Developer Portal                             | 25 |
|    |                                                            | 3.8.1 What is VXT Developer Portal               | 25 |
|    |                                                            | 3.8.2 Accessing the VXT Developer Portal         | 25 |
|    |                                                            | 3.8.3 User Roles                                 | 25 |
|    |                                                            | 3.8.4 The Dashboard                              | 26 |
|    |                                                            | 3.8.5 Application Lifecycle in the Portal        | 28 |
|    |                                                            | 3.8.6 Key Points                                 | 29 |
|    | 3.9                                                        | VXT Player                                       | 29 |
|    |                                                            | 3.9.1 Overview                                   | 29 |
|    |                                                            | 3.9.2 Functionality and Purpose                  | 30 |
|    |                                                            | 3.9.3 Virtual Screen                             | 30 |
| 04 |                                                            | PIRS Design Guidelines                           | 31 |
|    | 4.1                                                        | Overview                                         | 31 |
|    | 4.2                                                        | VXT Menu Bar                                     | 31 |
|    | 4.3                                                        | VXT Apps Menu (Marketplace)                      | 33 |
|    | 4.4                                                        | VXT App Details Page                             | 34 |
| 05 |                                                            | Understanding the WiNE Framework & WiNE API      | 38 |
|    | 5.1                                                        | Components That Make Up the WiNE Framework       | 38 |
|    | 5.2                                                        | What is WINE API?                                | 39 |
|    |                                                            | 5.2.1 Opening a Channel                          | 40 |
|    |                                                            | 5.2.2 Publishing and Subscribing                 | 40 |
|    |                                                            | 5.2.3 Closing a Channel                          | 41 |
|    | 5.3                                                        | What is a Manifest (JSON) File?                  | 41 |
|    |                                                            | 5.3.1 Overview                                   | 41 |
|    |                                                            | 5.3.2 Extension's Manifest                       | 42 |
|    |                                                            | 5.3.3 Widget's Manifest                          | 43 |
|    | 5.4                                                        | WiNE Data Endpoints                              | 44 |
| 06 |                                                            | Developing PIRS                                  | 48 |
|    | 6.1                                                        | Types of PIRS                                    | 48 |
|    | 6.2                                                        | What Makes Up a PIRS                             | 49 |

| 6.3 | Writing Your First VXT Extension (data & content-driven)                        |     |
|-----|---------------------------------------------------------------------------------|-----|
|     | 6.3.1 Overview                                                                  |     |
|     | 6.3.2 Events                                                                    |     |
|     | 6.3.3 Content and Categories (content-driven only)                              |     |
|     | 6.3.4 Conditional publishing                                                    |     |
| 6.4 | Writing Your First VXT Widget (content-driven only)                             |     |
|     | 6.4.1 Overview                                                                  |     |
|     | 6.4.2 Events                                                                    |     |
|     | 6.4.3 Making your Widget interactive in VXT Canvas                              |     |
|     | 6.4.4 Distinguishing between Widgets                                            |     |
| 6.5 | Creating Your First VXT Extension Manifest (JSON) File (data & content-driven)  |     |
| 6.6 | Creating Your First VXT Widget Manifest (JSON) File (content-driven only)       |     |
| 6.7 | Using SSSP or TEP API's in Your PIRS (content-driven only)                      |     |
| 6.8 | What Happens Next                                                               |     |
| 07  | Testing your Application                                                        |     |
| 7.1 | Ways you can test your Application                                              |     |
| 7.2 | VXT Developer Portal                                                            |     |
|     | 7.2.1 Prerequisites                                                             |     |
|     | 7.2.2 Step One - Uploading your Application to VXT Developer Portal             |     |
| 7.3 | WiNE Development Server for PIRS Applications                                   |     |
|     | 7.3.1 Prerequisites                                                             |     |
|     | 7.3.2 Step One - Project Setup                                                  |     |
|     | 7.3.3 Step One - Project Structure                                              |     |
|     | 7.3.4 Step One - Configuration Files                                            |     |
|     | 7.3.5 Step One - Server Implementation (server.js)                              |     |
|     | 7.3.6 Step Two - Opening Chrome with Disabled Security                          |     |
|     | 7.3.7 Step Three – Using VXT Mock App                                           |     |
|     | 7.3.8 Key Concepts for WiNE Development Server and VXT Mock App Usage           |     |
| 7.4 | Testing your Application directly in VXT Canvas                                 |     |
|     | 7.6 Testing your Application on your Physical Device<br>7.6.1 Steps for Testing | 108 |
|     | 7.7 Best Practices                                                              | 121 |
| 08  | Navigating SQA Phases for Seamless PIRS Inte<br>gration with Samsung VXT CMS    | 123 |
|     | 8.1 Minimum Application Requirements to Qualify for SQA                         | 123 |
|     | 8.2 The SQA Process explained                                                   | 124 |
|     | 8.3 Next Steps after SQA is Completed                                           | 128 |
| 09  | Partnership in Business as a Successful<br>Samsung VXT CMS Partner              | 129 |
|     | 9.1 Ownerships and Responsibilities                                             | 129 |
|     | 9.2 Maintaining & Updating Your PIRS                                            | 129 |
|     | 9.3 Providing Technical Support for PIRS                                        | 130 |
| 10  | WINE API Reference                                                              | 133 |
| 11  | Frequently Asked Questions                                                      | 172 |
|     | 11.1 Extension                                                                  | 172 |
|     | 11.2 Widget                                                                     | 172 |
|     | 11.3 WINE Framework                                                             | 173 |
|     | 11.4 Other                                                                      | 174 |
| 12  | Useful Links                                                                    | 175 |
| 13  | Appendix                                                                        | 176 |
|     | 12.2 Table of Figures (Tables)                                                  | 176 |
|     | 12.2 Table of Figures (Figures)                                                 | 177 |
| 14  | Who to Contact for More Information                                             | 180 |

# <span id="page-5-0"></span>**Welcome**

### **to Samsung VXT CMS PIRS Application Development**

#### **1.1 What is Samsung VXT CMS?**

Samsung VXT CMS (Content Management System) is a powerful Smart Signage platform that offers unparalleled versatility and potential. It sets itself apart from other Platforms on the Market by providing users and developers with access to a wide range of features and functionalities. With Samsung VXT CMS, you can expect to experience a new level of creativity and flexibility in managing your content. Whether you are a User or a Developer, Samsung VXT CMS revolutionizes the way you think about content management as a whole.

VXT, short for Visual eXperience Transformation, represents a significant milestone in Samsung's journey of delivering cutting-edge B2B solutions. This innovative Platform transcends traditional Digital Signage by offering unparalleled versatility and adaptability to meet evolving business needs. With VXT, Samsung continues to lead the industry in providing transformative experiences. First, Digital Signage in the late 2000s, thereafter, Smart Signage through the 2010s, and now ushering in a new era of Interactive Signage in the 2020s. Get ready to embrace the future with VXT and witness the endless possibilities it brings to your business.

Samsung VXT CMS supports the streamlined creation and integration of 3rd Party Apps that bring about a whole new level of vivid and engaging experiences for both Businesses and Consumers regardless of size, vertical, or level of expertise.

What's more, you can use Samsung VXT CMS not just on Samsung LFD (Large Format Displays), but also across a wide variety of 3rd Party Platforms all thanks to the platform agnostic nature of VXT Player (detailed further below).

<span id="page-6-0"></span>Continue reading this Guide to learn more about how you can take the existing awesomeness of your on-going business operations to new level that you have yet to witness coupled together in partnership with Samsung, and Samsung VXT CMS. The future is…now!

#### **1.2 What is Samsung VXT Canvas?**

A major Component of Samsung VXT CMS lays in the VXT Canvas. As with any modern CMS Platform, a User can design their own Content based on their specific requirements. This process is performed directly within VXT Canvas using the in-built features made available through its WYSIWYG User Interface. Once a new Content design has been fully created, it can directly be viewed in VXT Canvas (itself), or saved in the form of a VXT Canvas Project, and later published to a Screen running VXT Player. All these are then available directly within VXT CMS within the Content Menu.

Figure 1 VXT Canvas Overview.

![](_page_6_Figure_6.jpeg)

#### <span id="page-7-0"></span>**1.3 What is Samsung VXT Player?**

VXT Player is the Component of VXT that is responsible for playback of Content once it has been published and/or designed and published within Samsung VXT CMS or VXT Canvas. This Content can be of various Types and Formats such as Images, Videos, or Web Content. Due to the fact that Samsung VXT CMS also supports integration of 3rd Party Apps known as PIRS (Post Integrated Repeatable Solutions), or simply VXT Apps, VXT Player also supports rendering a special type of Web content leveraging the WiNE API Framework as detailed further in this Guide.

At the time of writing VXT Player can be used across the following Platforms: Web Browsers (Chrome, Edge, Firefox etc.) – known as a Virtual Screen, Samsung Tizen (4.0 and above), Android (10.x and above), and Windows (10 and above). Given the versatile nature of VXT Player, you can deploy almost any Device with a Screen, and use it directly with Samsung VXT CMS.

Figure 2 VXT Player.

![](_page_7_Picture_6.jpeg)

<span id="page-8-0"></span>

# **2. Becoming a B2B VXT Partner**

The Steps to Featuring your PIRS in Samsung VXT

## **2.1 Who is a B2B VXT Partner?**

In general, a B2B VXT Partner is either a System Integrator with development capabilities, or a Software House who wishes to embrace on a future with Samsung VXT CMS, and specifically shares interest in developing PIRS in the form of VXT Apps. This is the theory or otherwise baseline, however in practice it is also encompasses several other aspects, which you will want to become familiar with before deciding to embark on such relationship with Samsung. Continue reading to learn more about how to qualify as a B2B VXT Partner in the paragraphs that follow.

## **2.2 How to Qualify as a B2B VXT Partner?**

As of now becoming a B2B VXT Partner is primarily about your desire to develop PIRS throughout the tenure of your Contract. This means that you will devote your professional time also towards coming up and creating new VXT Apps that extend the native functionality offered within Samsung VXT CMS. It is also assumed that you have prior experience in writing Web Apps and/or you already are an existing Samsung B2B SSSP Partner.

As a B2B VXT Partner you are responsible for maintaining and updating your PIRS once it is released on Samsung VXT CMS. This involves keeping it up to date with changes in Web standards, and tweaking your codebase to ensure continued operability. In other cases, it means you will need to opt in to fixing errors within you PIRS once they are identified by either Samsung, or End Users who purchase your PIRS.

Additionally, as a B2B VXT Partner, you must agree to take ownership of your PIRS throughout its lifetime, or for however long it is featured on Samsung VXT CMS, and until licenses purchased by Users remain in active use. In practice, this signifies that you must participate in the role of ensuring Technical Support by addressing discovered issues in a timely manner such that they do not interrupt the daily usage of your PIRS by Users. These could involve handling standard technical problems, or fixing bugs as outlined above.

To succeed as a B2B VXT partner, your company and staff must also adhere to and adapt to changes within the WiNE Framework and WiNE API. <span id="page-9-0"></span>These components will continue to evolve, incorporating new features and addressing bugs. Consequently, you may need to modify your existing or upcoming PIRS to align with the evolving VXT Ecosystem, ensuring optimal performance and compatibility.

Samsung invites you to join forces and take your business operations to new heights by becoming a B2B VXT partner. As an existing Samsung Smart Signage Platform (SSSP) B2B Partner, you have the opportunity to embrace the next exciting chapter of your business and elevate VXT to unprecedented levels. Together let us shape the future of Digital Signage and create remarkable experiences for businesses and consumers worldwide.

## **2.3 How to Enroll as a B2B VXT Partner?**

Signing up as a B2B VXT Partner is aimed to be an easy process with minimum formalities. Please take a moment to appreciate these requirements in order to enjoy collaborating with Samsung and VXT.

To become a B2B VXT Partner you should have expertise in Web Development technologies and practices, preferably a portfolio of Web Applications that you have the means to showcase to us, or at least introduce as concepts, which you are capable of delivering in practise. If you are already a B2B SSSP Partner, then you will have already ticked this checkbox, and can proceed to also becoming a B2B VXT Partner (see NDA comment below).

To ensure the protection of proprietary information related to the WiNE Framework/API, VXT Developer Portal, and VXT Player, Samsung requires that you sign a Non-Disclosure Agreement (NDA). This agreement is necessary for Partners who are already part of the B2B SSSP Program, or those who plan to become one. We will verify the existing NDA and request an updated version if needed. Please note that signing an NDA is essential to maintain the confidentiality of sensitive information shared during our collaboration.

<span id="page-10-0"></span>

## **2.4 What Information to Share with Samsung?**

When applying to become a B2B VXT Partner, and unless we already know you, i.e. you are already a B2B SSSP Partner, we would like to receive from you the following information:

- Your Company (Business) Name,
- Your Website,
- Your Country of residence,
- Countries you already have a business presence in,
- Market Verticals you already serve,
- Your Portfolio of Web Applications,
- Key Contact Information.

Please share this required information with your local Samsung Pre-Sales representative when applying to become a B2B VXT Partner.

## **2.5 What Happens Next After a Successful Enrollment?**

Once your Company embarks on an exciting and prosperous journey with Samsung in the form of a B2B VXT Partner, the time is ripe to discuss future plans on how we can together make Samsung VXT CMS best-in-class, and ignite our joint collaboration to a long series of success stories.

During these Meetings and exchanges of further information, we will want to discuss your ideas for PIRS, how you would seek their implementation, what Verticals these could cater for, and what Countries would these PIRS be targeted towards. Use this time to share your plans and enthusiasm, and let us know on any constraints on your end in order to make these visions a reality.

## <span id="page-11-0"></span>**3. Understanding Key VXT Concepts**

Understanding the various Elements and how PIRS interact with them

## **3.1 VXT Canvas**

Once your PIRS is approved and integrated into the Samsung VXT CMS, it will be automatically accessible to all CMS users based on the regional support specified for the PIRS. To utilize PIRS, users need to log into VXT CMS using their Samsung Account. After logging in, they will see the VXT CMS dashboard as the initial view. From then on, users can navigate to VXT Canvas using one of the following paths:

#### 3.1.1 Accessing VXT Canvas

![](_page_11_Figure_7.jpeg)

![](_page_11_Figure_8.jpeg)

<span id="page-12-0"></span>Table 3 Accessing VXT Canvas (content item).

![](_page_12_Figure_3.jpeg)

#### 3.1.2 Canvas Features

- •Opens in a new browser tab.
- Various content creation tools, including:
  - Menu: A comprehensive list of options.
  - Sidebar: Displays relevant content based on menu selections.
  - Canvas Area: Supports adding multiple pages with custom titles, page movement, duration adjustment, and transitions.
  - Top Menu: Provides VXT Canvas Project management options (saving, resetting, etc.), as well as additional content creation tools (such as ruler, guides, etc.) and access to manual and more information about VXT Canvas.
  - Property Panel: Canvas customization options, as well as elementspecific properties displayed upon selection, allowing for extra customization of these elements.
  - Bottom Panel: Page management, including moving pages and adding a prime page (content shown on all subsequent pages as a bottom layer), zoom functionalities.

Figure 3 VXT Canvas Components.

![](_page_12_Picture_14.jpeg)

<span id="page-13-0"></span>

## **3.2 VXT Menu**

The VXT Menu, located on the vertical leftmost area of the VXT Canvas User Interface, is a key component for navigating through VXT Canvas.

#### 3.2.1 Exploring the VXT Menu

The following sections are available:

![](_page_13_Picture_6.jpeg)

![](_page_13_Figure_7.jpeg)

When User has selected and installed a PIRS Application from Apps, its icon will be displayed in the Menu bar, just under the Apps icon. It is possible to have multiple Applications installed - their icons will be displayed one after the other in a vertical direction.

## **3.3 VXT Sidebar**

This is the panel that unfolds after User clicks on any icon in the Menu. It shows the details of each section, allowing for selecting elements and dragging and dropping them into the canvas area.

#### <span id="page-14-0"></span>3.3.1 Templates

The Templates section offers a wide range of predesigned templates, enabling users without design expertise to create content efficiently. For a PIRS developer, the most important feature when it comes to Templates is the "POS" label. It indicates, that this particular Template can be populated with data provided by a PIRS Application (to be more specific, a PIRS Application of Data Driven type).

Figure 5 VXT POS-ready Templates.

![](_page_14_Figure_5.jpeg)

[More on PIRS Application Types can be found in "Developing PIRS" Section –](#page-47-0) [Chapter "Types of PIRS".](#page-47-0)

#### 3.3.2 Art

The Art section offers a diverse range of paintings, photos, and other visual content. Allows for selecting images from various categories and customizing their properties using the element's Property Panel. Because Art is copyrighted content, modification options are limited.

Figure 6 VXT Art.

![](_page_14_Figure_10.jpeg)

#### <span id="page-15-0"></span>3.3.3 Widgets

Widgets are movable, resizable elements with various sources and effects, including menu boards and clocks. For a PIRS developer, the most important feature when it comes to Widgets is the "Menu Board" category. These Widgets can be populated with data provided by your PIRS Application (to be more specific, a PIRS Application of Data Driven type).

Figure 7 VXT Widgets.

![](_page_15_Figure_5.jpeg)

[More on PIRS Application Types can be found in "Developing PIRS" Section –](#page-47-0) [Chapter "Types of PIRS".](#page-47-0)

#### 3.3.4 Media

This section allows for loading media content such as images, videos, web content and documents from your VXT Workspace. Figure 8

VXT Media.

![](_page_15_Figure_10.jpeg)

#### 3.3.5 Text

Allows for adding and customizing text using the element's Property Panel.

<span id="page-16-0"></span>Figure 9 VXT Text.

![](_page_16_Picture_5.jpeg)

#### 3.3.6 Shapes

In this section, it is possible to add shapes and adjust their properties using the element's Property Panel.

Figure 10 VXT Shapes.

![](_page_16_Picture_9.jpeg)

#### 3.3.7 Library

The Library allows for uploading files from your device and searching and loading royalty-free images from Pixabay.

Figure 11 VXT Library.

![](_page_16_Picture_13.jpeg)

#### <span id="page-17-0"></span>3.3.8 Apps

The Apps section serves as a VXT Marketplace, where PIRS Application are grouped into categories and are waiting to be found and installed. This is where your PIRS Application will be located after its release, under a category selected by you.

Figure 12 VXT Apps.

![](_page_17_Picture_5.jpeg)

After Your Application has been selected (but not installed yet), it will display App Details Page in the Sidebar.

Once your Application has been installed and opened, the VXT Sidebar is where the Application Settings (if your App features any) and Extension Output/Metadata is displayed. We will discuss these Components in detail in the upcoming Chapters.

Figure 13 VXT Sidebar – Extension Output.

![](_page_17_Picture_9.jpeg)

<span id="page-18-0"></span>

## **3.4 VXT Property Panel**

VXT Canvas features a generic Property Panel, which is visible:

- 1 When canvas area is empty, or
- 2 When we click on the empty space of canvas area.

Figure 14

VXT Generic Property Panel.

![](_page_18_Picture_8.jpeg)

Every element (like templates, text, shapes, etc.) has its own Property Panel, which allows for further customization of it. It is visible once an element has been selected.

Below you can see an example of a Property Panel of a Text element.

Figure 15

VXT Text Element's Property Panel.

![](_page_18_Picture_13.jpeg)

The same is true for your PIRS Application. Though it is not mandatory, it is highly recommended that your Application features a Property Panel to provide user-controllable options due to enhanced versatility it offers.

In the example picture below you can see a custom Property Panel defined by a PIRS developer using available Configuration Objects.

<span id="page-19-0"></span>Figure 16 VXT PIRS Property Panel.

![](_page_19_Picture_5.jpeg)

[More on how to define custom Property Panel can be found in the "Developing](#page-78-0) [PIRS" Section – Chapter "Creating your first VXT Widget Manifest \(JSON\) File](#page-78-0) [\(content-driven only\)".](#page-78-0)

## **3.5 VXT PIRS Application**

PIRS = Pre-Integrated Repeatable Solution.

- Diverse Solutions: Serving multiple markets.
- Development: Created and uploaded by Partners or by Samsung as in-house VXT Applications.
- Integration: Seamlessly integrated within VXT, allowing users to install and use them without additional developments.
- Marketplace: VXT offers a marketplace for various PIRS applications to be easily accessed and installed.

PIRS can be developed in any one of two ways, which differ depending on the role our Application is to service within VXT Canvas and VXT Player. These can be broken down into:

- •Data Driven Applications
- Content Driven Applications

In order to integrate an App into VXT Canvas, you need to observe rules related to file structure and learn about the Framework, within which the Apps operate and communicate with VXT (the WiNE Framework).

Core component of every PIRS Application is Extension. Some Applications (of Content Driven Type) feature also the Widget Component. A high-level overview of both Components has been presented in the Chapters below.

<span id="page-20-0"></span>Figure 17 VXT PIRS Overview.

![](_page_20_Picture_5.jpeg)

All of the above will be discussed in great detail in the upcoming Chapters.

## **3.6 VXT Extension**

#### 3.6.1 Purpose and Functionality

From the moment a PIRS is installed and opened in VXT Canvas, the first Component that is loaded is Extension. It is displayed within the left VXT Sidebar area and can be thought as a place to present all the available Widget's options / designs, which may also be grouped into Categories (for Content-Driven applications) or a place to display meaningful information on how to use the App (for Data-Driven applications).

This can be preceded by optional Settings, which is a place where User may configure our Application to customize their user experience and tailor it to their needs (for example, by selecting a language). When User makes their selection, then is presented with appropriate set of Widgets (for Content-Driven applications), or proper Metadata (for Data-Driven applications) that corresponds with their choices made in Settings (for example, the Widgets that display content only in selected language or Metadata that displays information in selected language).

#### 3.6.2 UI Overview

For Content-Driven Application, the UI of Extension Component can look as follows:

<span id="page-21-0"></span>![](_page_21_Picture_4.jpeg)

For Data-Driven Application, the UI of Extension Component can look as follows:

![](_page_21_Picture_6.jpeg)

#### <span id="page-22-0"></span>3.6.3 UI Deep Dive

In order to fully understand Extension as a PIRS Component, its role and possibilities, we must know what parts it's made of. In order to prevent misunderstandings, we will divide the Elements into 3 sections:

- Red section: Represents VXT Canvas elements that we (as PIRS developers) cannot impact in any ways (but we can make our App respond to User's interactions with some of them).
- Purple section: Represents PIRS elements that must appear within Extension (are obligatory).
- Green section: Represents PIRS elements that we can pick and choose, mix and match (more on that later).

Since the elements of Settings will be the same for both Content-Driven and Data-Driven Apps, we will discuss them only once, in a wider context.

Figure 22

Elements of Settings.

For Content-Driven PIRS, the Extension Output consists of the following elements:

<span id="page-23-0"></span>Figure 23 Elements of Extension Output.

![](_page_23_Figure_4.jpeg)

For Data-Driven PIRS, we are working with Metadata, which is made of elements described below:

Figure 24 Elements of Metadata.

![](_page_23_Figure_7.jpeg)

<span id="page-24-0"></span>

## **3.7 VXT Widget**

Widget is the content (or, to be more precise, a web application) that is displayed first on canvas area in VXT Canvas, and then on the screen in VXT Player. It is launched (loaded onto canvas area) when User clicks on its graphical representation (thumbnail) in Extension (on the left sidebar). If an App features a Property Panel, then the Widget is subject to various modifications through elements of Property Panel made by the end User, until they are happy with the look and feel of the content. Then, the project is saved in VXT CMS and can be published to the screen running VXT Player. Of course, the project can be later modified and/or deleted. We can think of the Widget as an essence of VXT project created with the use of PIRS in VXT Canvas.

## **3.8 VXT Developer Portal**

#### 3.8.1 What is VXT Developer Portal

It is a place, where you can upload your Application, preview it in VXT Canvas to get an idea of how it looks and how the components work together (and if there is something to improve, you can edit it), initialize the Review process by sending your App to Review, as well as track its progress towards an official release.

#### 3.8.2 Accessing the VXT Developer Portal

Once you've gained access to your VXT Workspace as a partner, head to the Samsung VXT Developer Portal (https://developer.samsungvx.com). If you haven't enrolled yet, kindly follow the steps described in VXT Developer Portal Enrollment Guide.

#### 3.8.3 User Roles

The Samsung VXT Developer Portal assigns various distinct roles. Let's briefly discuss the ones that are the most important when it comes to PIRS development, testing and releasing:

- DEVELOPER/REPRESENTATIVE DEVELOPER (hereinafter referred to as USER): A third-party company looking to distribute their assets through VXT. As a user, you can upload, preview, edit, submit for review and request termination of your PIRS application (delete). User is essentially the App's owner.
- OPERATOR: A Samsung employee managing the release process of the aforementioned assets.

#### <span id="page-25-0"></span>3.8.4 The Dashboard

Upon successful login to the VXT Developer Portal, you'll be greeted by the dashboard.

> NOTE: As VXT Developer Portal is continuously evolving, below pictures may slightly differ from the actual Portal.

Figure 25 VXT Developer Portal Dashboard.

![](_page_25_Picture_6.jpeg)

In the center of the platform, you'll find a division showing the number of apps currently in various statuses. There are 8 states an application can be in:

- CREATED: The app has been created locally in the VXT Developer Portal but hasn't been uploaded to the server. Changes might be lost at this stage.
- UPLOADED: The app's source code has been uploaded to the VXT Developer Portal's server.
- REVIEW: The app's owner has submitted the App to Samsung Team to begin the process of checking its readiness for a release. Review is the initial stage of checking the App. User cannot modify it anymore, unless requested by Samsung Team.
- TESTING: The operator has confirmed that the app meets all necessary requirements and forwarded it to a tester for comprehensive quality verification.
- APPROVED: The tester has provided feedback indicating the Application is of sufficient quality to be published in VXT.

- <span id="page-26-0"></span>• REJECTED: The operator has identified issues that prevent the App from being included in VXT.
- PUBLISHED: The App is now available in VXT Marketplace for installation and purchase.
- TERMINATION: The App's owner has decided it no longer meets their needs and wants it removed from VXT. In order for it to happen, they click the "delete" button and thus a termination request is sent.
- TERMINATED: Operator terminates the App, which the termination request is related to. The App is no longer available neither in VXT Canvas, nor in VXT Developer Portal.

By clicking on each section, users are automatically redirected to Applications in the selected status.

Figure 26 VXT Apps Status (dashboard).

![](_page_26_Picture_8.jpeg)

Figure 27 VXT Apps Status (apps menu).

![](_page_26_Picture_10.jpeg)

Users can then utilize the 'All Statuses' dropdown list in the top-left corner to change the status view.

<span id="page-27-0"></span>![](_page_27_Picture_2.jpeg)

3.8.5 Application Lifecycle in the Portal

Figure 29 Application Lifecycle in VXT Developer Portal.

![](_page_27_Figure_5.jpeg)

This diagram illustrates the lifecycle of an application within the Samsung VXT Developer Portal, divided into two main sections:

#### • Upper section (PIRS LIFECYCLE - STATE DIAGRAM)

- Applications start in the CREATED state.
- By completing the App upload process, Users can make their App move from CREATED to UPLOADED state.
- Users can freely edit UPLOADED Applications.

- <span id="page-28-0"></span>• Users can request termination for UPLOADED applications by clicking the delete button.
- Users can request termination for PUBLISHED applications by clicking the delete button.
- Operators can move App entities from TERMINATIONREQUESTED to TERMINATED state.

#### • Lower section (PIRS LIFECYCLE - REVIEWING)

- Users submit UPLOADED App entities for review.
- IN REVIEW applications can either be:
  - sent for testing by operators, or
  - ejected by operators.
- Applications in TESTING state can either be:
  - Approved by operators, or
  - Rejected by operators.
- For APPROVED applications:
  - Operators can publish them.
  - Users can request termination.

#### 3.8.6 Key Points

- •User Actions: Uploading, editing, submitting for review, and requesting termination.
- •Users can also view their Apps in VXT Canvas.
- •Operator Actions: Requesting tests, approving, rejecting, publishing, and terminating App entities.

## **3.9 VXT Player**

#### 3.9.1 Overview

Having understood the individual components that constitute a PIRS and the environment, which it is processed in (VXT Developer Portal) and the environment that it lives within (VXT Canvas), it is crucial to comprehend the role of VXT Player – the environment that the App's core component is displayed in, as a final result.

<span id="page-29-0"></span>Understanding the role of VXT Player is no less important that comprehending the other concepts, as this is the place that your App will be visible not only to the people who have purchased and installed your App in VXT Marketplace, but also to the public – potentially thousands of people. Having fully embraced this idea, we can now see the importance of ensuring good integration of your App with VXT Player.

#### 3.9.2 Functionality and Purpose

If you are a Samsung B2B SSSP/TEP Partner, you know the procedure of making your SSSP/TEP Applications run on a screen and that they would run directly within the Chromium-based Web Engine common to all Samsung Tizen 4.0 and above LFDs (with differing Web Engine versions, however). On the other hand, PIRS, once they are published to selected screens, they operate through the VXT Player, so another layer comes into play (Chromium Web Engine – VXT Player – your PIRS Application).

Leveraging VXT Player, compatibility across different operating systems, including non-Samsung screens is achieved. VXT Player supports the following operating systems to ensure a seamless user experience:

• Tizen: Version 4.0 and above

• Android: Version 10.0 and above

• Windows: Versions 10, 11, IoT (64-bit), with the following specifications:

▪ Processor: Intel i5 and above

▪ Memory: 8 GB or more

▪ Storage: 256 GB SSD or more ▪ Display: 4K (FHD, UHD) support

… and we are committed to expanding this list in the future based on business demands.

#### 3.9.3 Virtual Screen

VXT also introduces a concept of Virtual Screen, which runs in your web browser. It is a good, temporary alternative for showcasing purposes, or as a testing tool. It is a great solution if you don't have a physical screen – with Virtual Screen you can display your content anyway!

## <span id="page-30-0"></span>**4. PIRS Design Guidelines**

Making sure your App adheres to VXT Design Standards

## **4.1 Overview**

Every PIRS Application should adhere to VXT Design Standards for seamless integration into the VXT environment. Apart from source code (Extension and Widget), you need to provide the following Components:

- App Name
- App Icons (2)
- App Cover Logo
- App Promotion Image (1-5)
- App Description Title
- App Description
- Content Provider Name

These PIRS Components should be considered in a wider context of VXT Canvas environment – namely, the following sections:

- VXT Menu Bar
- VXT Apps Menu (Marketplace)
- VXT App Details Page

Let's go over these sections one by one and understand the guidelines for each PIRS Component.

## **4.2 VXT Menu Bar**

Figure 30 VXT Menu - icons, name.

![](_page_30_Picture_20.jpeg)

Table 4

<span id="page-31-0"></span>VXT Menu - App Name Specifications.

| 1. App Name       |                                                                                                                  |
|-------------------|------------------------------------------------------------------------------------------------------------------|
| Description       | VXT Menu Bar will display Application Name with a font size of 12px.                                             |
| Guidelines        | Up to 6 characters are allowed (based on English capital 'W').                                                   |
| Extra Information | If Application Name exceeds the aforementioned limit, ellipsis ('...') will be added to the end of<br>the title. |

Table 5

VXT Menu - App Icons Specifications.

![](_page_31_Figure_7.jpeg)

## **4.3 VXT Apps Menu (Marketplace)**

<span id="page-32-0"></span>Figure 31 VXT Apps Menu - logo, promotion image.

![](_page_32_Picture_4.jpeg)

Table 6 VXT Apps Menu – App Logo Specifications.

![](_page_32_Figure_6.jpeg)

Table 7

<span id="page-33-0"></span>VXT Apps Menu - Promotion Image Specifications.

| 2. Promotion Image |                                                                                       |
|--------------------|---------------------------------------------------------------------------------------|
| Description        | VXT Apps Menu displays a promotion image instead of App Logo to promote special Apps. |
| Guidelines         | Please refer to PROMOTION IMAGES table in VXT App Details Page below.                 |
| Extra Information  | Please refer to PROMOTION IMAGES table in VXT App Details Page below.                 |

## **4.4 VXT App Details Page**

Figure 32

VXT App Details Page - logo, name, content provider, promotion images, description title, description.

![](_page_33_Figure_8.jpeg)

#### Table 8

<span id="page-34-0"></span>VXT App Details Page - App Logo Specifications.

| 1. App Logo       |                                                                                              |
|-------------------|----------------------------------------------------------------------------------------------|
| Description       | VXT App Details Page will display App logo with its size automatically reduced to 56 x 56px. |
| Guidelines        | You don't have to create another size of App logo.                                           |
| Extra Information | -                                                                                            |

#### Table 9

VXT App Details Page - App Name Specifications.

| 2. App Name       |                                                                                                     |
|-------------------|-----------------------------------------------------------------------------------------------------|
| Description       | VXT App Details Page will display App Name with a font size of 14px.                                |
| Guidelines        | Up to 16 characters are allowed (based on English capital 'W').                                     |
| Extra Information | If App Name exceeds the aforementioned limit, ellipsis ('...') will be added to the end of the name |

#### Table 10

VXT App Details Page - Content Provider Specifications.

| 3. Content Provider Name |                                                                                                                   |
|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| Description              | VXT App Details Page will display Content Provider name with a font size of 12px.                                 |
| Guidelines               | Up to 13 characters are allowed (based on English capital 'W').                                                   |
| Extra Information        | If Content Provider Name exceeds the aforementioned limit, ellipsis ('...') will be added to the end of the name. |

Table 11

<span id="page-35-0"></span>VXT App Details Page - Promotion Images Specifications.

![](_page_35_Figure_4.jpeg)

Table 12

<span id="page-36-0"></span>VXT App Details Page - Description Title Specifications.

| 5. Description Title |                                                                                                                                                                                                                                            |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description          | VXT App Details Page will display Description Title with a font size of 20px.                                                                                                                                                              |
| Guidelines           | Up to 30 characters in two lines are allowed (based on English capital 'W').                                                                                                                                                               |
| Extra Information    | Description Title is optional. If there's no Description Title provided, the Description body will<br>take its place.<br>If Description Title exceeds the aforementioned limit, ellipsis ('...') will be added to the end of<br>the title. |

#### Table 13

VXT App Details Page - Description Specifications.

| 6. Description    |                                                                                                          |
|-------------------|----------------------------------------------------------------------------------------------------------|
| Description       | VXT App Details Page will display Application Description with a font size of 14px.                      |
| Guidelines        | If Description Title is provided: Up to 300 characters are allowed (based on English capital 'W').       |
| Guidelines        | If no Description Title is provided: Up to 360 characters are allowed (based on English capital<br>'W'). |
| Extra Information | -                                                                                                        |

## <span id="page-37-0"></span>**5. Understanding the WiNE Framework & WiNE API**

Understanding the various Elements and how PIRS interacts with them

## **5.1 Components That Make Up the WiNE Framework**

Samsung VXT CMS introduces innovative ways to establish an Environment where PIRS Applications operate and communicate. At the heart of this development lies the WiNE Framework (Widget aNd Extension), and this is where all its concepts and components can be mapped. To gain a comprehensive understanding of the WiNE Framework and PIRS components, refer to the diagram below.

Figure 33 WiNE Framework Overview.

![](_page_37_Picture_7.jpeg)

The WiNE Framework is composed of four main sections: VXT Canvas, VXT Player, Samsung VXT Backend and (optionally) Partner Backend. To have a better understanding, it is recommended to view the above in blocks viewed from left to right.

• VXT Canvas is where User can configure their VXT Canvas Content (and begin working with any VXT Application), therefore can decide, what exactly they want to display on Screen.

- <span id="page-38-0"></span>• Both PIRS, as well as the VXT Canvas Content itself, are hosted in Samsung VXT Backend.
- Any PIRS might require its own Backend, too (it's up to each PIRS Developer).
- •Once User has completed configuration of their VXT Canvas Content, it's time to publish it to a Screen - this is where VXT Player takes control.

The WiNE API remains a common denominator, both before and after a PIRS is published a Screen running VXT Player, for it controls flow (communication) of data between the individual Application Components and VXT (namely VXT Canvas and VXT Player).

You might have noticed that VXT Extension (alongside with its own Manifest) is not exported over to VXT Player. This PIRS Component lives only within the environment of VXT Canvas. What is sent to VXT Player, upon publishing the Content to a Screen, is the Widget itself. Its "config from user interaction" part allows for editing published Content in VXT Canvas and seeing results on the Screen nearly immediately after saving the changes.

> NOTE: A PIRS displayed on a Screen via VXT Player will always feature a Widget, regardless of whether it's of Data-Driven or Content-Driven type. A Data-Driven PIRS will feature VXT built-in Widget (namely, a POS-ready Template or POS-ready Widget), whereas a Content-Driven PIRS will feature its own, custom-made Widget.

All individual VXT App Components (Extension, Widget, Manifests) will be discussed in detail in the following Chapters.

## **5.2 What is WiNE API?**

As we have explained in the previous Chapter, WiNE API is what makes the communication between VXT and PIRS possible, as all communication between your PIRS Application's Components (Settings and Extension, Extension and Widget, Property Panel and Widget) must go through VXT Canvas. This is made possible and is performed using a Channel.

#### <span id="page-39-0"></span>5.2.1 Opening a Channel

Before any data may be received or sent from your Application, the Channel itself must be opened – both in Extension's index.js and Widget's index.js file. Opening a Channel is akin to creating an instance of a Channel object – we call a function named createChannel() and pass a unique Channel Id. It is useful to save the outcome inside a variable, giving it a descriptive name, as presented in an example below:

channel = \$vxt.createChannel(\$vxtSubChannelId);

#### 5.2.2 Publishing and Subscribing

Once a Channel is opened and a handle to it is available, the Channel object has two methods: subscribe (receive data from VXT Canvas) and publish (send data to VXT Canvas). In the examples below, we have wrapped "event" and "response" inside angle brackets to indicate that those are just mock variables for now. We will dive deeper into Events and Responses later.

channel.subscribe( " <event> ", ( <response> ) => { //do something }); channel.publish( " <event> ", { <response> });

#### Table 14 Publish&Subscribe Overview.

| How does<br>subscribing work? | VXT Canvas is responsible for listening for changes and giving you information about them. Your<br>Application is responsible for reacting to it. Every time User makes a change, you will get an Event with<br>some payload. It is possible only if you're expecting this particular information (subscribing to it). It's<br>then up to the Application to decide, what to do with it. |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| How does<br>publishing work?  | You can publish something to make it display in VXT Canvas. More information about what exactly<br>can be published and how to do it can be found later in this Guide.                                                                                                                                                                                                                   |

The most important concept to grasp when it comes to WiNE API is that very little happens here automatically. The communication is mostly based on information exchange. VXT Canvas gives us some information (namely about User's selections in Settings, User's changes of Orientation, User's Search Queries and changes in Property Panel) and it's up to us to decide later what to do with given information. We can, for example: manipulate the look and feel our Widget, save some information in our Database, or make something appear in VXT Canvas' UI using the .publish method, for example: display a list of available Widgets, display Metadata, post a toast message, or change our Property Panel. What we can publish is strictly defined and this is the same for what information we can receive from VXT via .subscribe method, <span id="page-40-0"></span>and this is what we're going to discuss in great detail in Chapter "Developing PIRS". For now, it is important to mention that some Events can be published both by Extension and Widget (), and some can be published only by Widget (). The same applies to subscribing – Extension can subscribe to a "get" event only, whereas Widget can subscribe to such Events as , and . [A complete list of](#page-132-0) [Events can be found in "WiNE API Reference" Section at the end of the Guide.](#page-132-0)

#### 5.2.3 Closing a Channel

When you don't need Channel anymore (for example, when User discards the project), it should be closed to prevent memory leaks.

channel.close()

## **5.3 What is a Manifest (JSON) File?**

#### 5.3.1 Overview

So far, we've only discussed the JavaScript logic that is possible to implement through WiNE API, but there is another WiNE API element to discuss – the Manifest File.

Manifest Files define what is going to be displayed as PIRS Settings (used for customizing User Experience within the Application), as well as PIRS Property Panel (used for customizing the look and feel of selected Widget). As you already learned from the "Understanding Key VXT Concepts", PIRS Settings are located within VXT Sidebar to the left, whereas Property Panel is located on the right side of VXT Canvas. Both of these can play crucial role in defining the end result, which will be displayed on Screen, however they are not mandatory – an App can serve its purpose even without Settings or Property Panel. Having the above in mind, while PIRS Settings and PIRS custom Property Panel are not obligatory, the Manifest Files are, so make sure to include them inside your App packages [\(you can find more information](#page-47-0) [about App packages in "Developing PIRS" Section\)](#page-47-0).

A Manifest for PIRS Settings is called "Extension's Manifest", whereas a Manifest for PIRS Property Panel is called "Widget's Manifest". Please note, that for data-driven type of Application, only Extension's Manifest can exist, as it doesn't feature its own Widget, but uses VXT built-in Template/ Widget with a built-in Property Panel designed specifically for Data-Driven PIRS. From now on, please bear in mind that "Extension's Manifest" will be discussed in the same way for both Data-Driven and Content-Criven PIRS, and the information about "Widget's Manifest" will be applicable to contentdriven Applications only.

<span id="page-41-0"></span>The elements of both Settings and Property Panel can be defined using configuration objects. Each object features a "type" property, which specifies, what kind of element will be drawn in the UI (for example, a text input box, a dropdown, or a toggle). [A complete list of configuration objects \(with examples\) can be](#page-132-0) [found in "WiNE API Reference" Section.](#page-132-0)

One last thing that applies to both Extension's Manifest and Widget's Manifest is that they are both JSON files, so a JSON format is the only format required and understood by VXT Canvas.

> NOTE: Configuration objects missing any mandatory properties will not be rendered in the UI, and an error will be thrown to the console.

#### 5.3.2 Extension's Manifest

As we have already mentioned, Extension's Manifest File describes what will be displayed as PIRS Settings. These are the first thing that User sees, having installed and opened your PIRS, and this is where you can give them an option to customize their User experience of your App – for example, select their preferred language. You will be able to detect their selection later in your code and adjust your Application accordingly [\(more on how to do it](#page-47-0) [in "Developing PIRS" Section\)](#page-47-0).

An important thing to note is that PIRS Settings can be defined only once and cannot be dynamically changed in any way.

An Extension's Manifest File is made of an array of configuration objects:

```
 {
 },
 {
 },
 {
 }
```

[A complete list of configuration objects \(with examples\) can be found in "WiNE API](#page-132-0) [Reference" Section.](#page-132-0)

#### <span id="page-42-0"></span>5.3.3 Widget's Manifest

Widget's Manifest File describes what will be displayed as PIRS custom Property Panel. These are used for configuring the Widget and deciding, what the end result will look like on a Screen. For example, you can give your User a possibility to change the text color or select their company logo. You will be able to detect their selection later in your code and adjust your Widget's look accordingly [\(more on how to do it in "Developing PIRS" Section\)](#page-47-0).

An important thing to note is that PIRS Property Panel (unlike PIRS Settings) can be dynamically updated in your code. Another information to grasp is that Widget's Manifest is not the only way of defining Property Panel – it is also possible (and sometimes advised) to do it from within Extension – [more](#page-47-0) [information on that can be found in "Developing PIRS" Section](#page-47-0).

A Widget's Manifest File is an object, which takes Property Panel's Tab Names as properties. Each of these properties has an array of configuration objects inside (similar to Settings):

```
 " <Property Panel's Tab Name 1> ": [
 {
 {
 {
 }
 ],
 " <Property Panel's Tab Name 2> ": [
 {
 {
 {
 }
 ],
 " <Property Panel's Tab Name n> ": [
 {
```

```
 {
 {
 }
 ]
```

An important thing to note is that tab names are displayed in the UI in alphabetical order.

## **5.4 WiNE Data Endpoints**

The last feature of WiNE API is the concept of WiNE Data Endpoints (REST API). As the name may suggest, these are utilized solely by Data-Driven PIRS to make the data (stored and managed by various data services) available to VXT – so that it can later populate built-in, POS-ready Templates and Widgets with retrieved data. The correct use of WiNE Data Endpoints is the most crucial part of any data-driven App. VXT Canvas and VXT Player will call these Endpoints on demand, depending on the User's action.

From the above information we can conclude that Partner's Data-Driven PIRS becomes a Data Provider component, which gathers, manipulates and provides data to VXT and relies heavily on its backend service.

The schema looks as below…

…where "Base URL" stands for Data Provider's server, which implements specified REST API Endpoints for VXT to call. It is, essentially, a backend service host URL of Data Provider.

[A complete WiNE REST API Data Enpoint list \(with examples\) can be found in "WiNE API](#page-132-0) [Reference" Section.](#page-132-0)

A simplified flow of calling the endpoints can be described in the following way:

<span id="page-44-0"></span>Figure 34 Data-Driven App's Communication Flow - Metadata.

![](_page_44_Figure_4.jpeg)

Table 15

<span id="page-45-0"></span>Data-Driven App's Communication Flow - Metadata.

| Step | API & Response                                                                                                                                            | Additional Information                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 2    | 1. Request: GET auth<br>2. Response:<br>{<br>"posType": "Service 1",<br>"status": "Not Connected",<br>"message": "Need to sign into Service 1"<br>}       | Get: auth/<br>1. as many requests (API calls) as many<br>services (if list of service providers is<br>defined in metadata)<br>2. OR one request querying for ALL service<br>providers (if list of service providers is not<br>defined in metadata)<br>In auth/ request default is "ALL" and all<br>services are expected to be returned.<br>HEADERS:<br>1.'x-api-key' (Required) : API key.<br>Generated from VXT Canvas.<br>2. 'x-service-provider' (Required): Specific<br>POS service name. |
| 3    | 1. Request: GET auth/getAuthUrl<br>2. Response:<br>{<br>"posType": "Service 1",<br>"targetUrl": "https://connect.service1/authorize?client_id=xyz"<br>}   | UI Result: A popup window opens with<br>specified URL.                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| 5    | 1. Request: GET auth/<br>2. Response:<br>{<br>"posType": "Service 1",<br>"status": "Connected",<br>"message": "Already connected to Service 1"<br>}       | UI Result: Button changes from "Sign In"<br>to "Sign Out".<br>After closing the pop-up, auth/ is sent<br>again but only once (with this specific<br>service provider included in request<br>headers)                                                                                                                                                                                                                                                                                           |
| 6    | 1. Request: GET auth/disconnect<br>2. Response:<br>{<br>"posType": "Service 1",<br>"status": "Disconnected",<br>"message": "Successfully signed out"<br>} | UI Result: Button changes from "Sign Out"<br>to "Sign In".                                                                                                                                                                                                                                                                                                                                                                                                                                     |

<span id="page-46-0"></span>Figure 35 Data-Driven Apps Communication Flow - Edit Menu Items.

## <span id="page-47-0"></span>**6. Developing PIRS**

Developing your very first VXT Application

## **6.1 Types of PIRS**

Throughout this Guide we have been mentioning two types of PIRS: Data-Driven and Content-Driven. Before we start developing PIRS, it is important that we summarize and remember the key differences and features of both of these types.

Table 16

Types of PIRS.

| Type               | Description                                                                                                                                                                                                                                                                                                                                                                                             | Example                                  | Keywords                                                                                     | Type-Specific<br>Chapters                                                                                                                                                                                                            |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| data<br>-driven    | This kind of application interacts<br>with VXT built-in templates by<br>loading data from external sources<br>into them.<br><br>It utilizes Metadata to guide User<br>and display instructions how to<br>use it.<br><br>Uses a predefined list of REST<br>API Data Endpoints, which will be<br>called by VXT Canvas to obtain data<br>from data sources.<br><br>Currently supports only menu<br>boards. | Link My POS by Wisar Digital<br><br><br> | Extension<br>Settings<br>Sidebar<br>Metadata<br>Data connector<br>Data Endpoints<br>REST API | WINE Data<br>Endpoints (data-<br>driven only)                                                                                                                                                                                        |
| content<br>-driven | This kind of application provides<br>visual content through its own,<br>custom-made Widget, with<br>optional configuration options via<br>Property Panel.<br><br>It provides a list of Widgets<br>grouped into categories.                                                                                                                                                                              | Ngine Real Estate by Ngine<br><br><br>   | Extension<br>Settings<br>Sidebar<br>Categories<br>Content<br>Widget<br>Property Panel        | Writing your<br>first VXT Widget<br>(content-driven<br>only)<br><br>Creating your<br>first VXT Widget<br>Manifest (JSON)<br>File (content-driven<br>only)<br><br>Using SSSP or TEP<br>API's in your PIRS<br>(content-driven<br>only) |

Application development process will differ immensely depending on what type of Application you decide to develop.

<span id="page-48-0"></span>

## **6.2 What Makes Up a PIRS**

When it comes to uploading our PIRS to VXT Canvas through VXT Developer Portal, you are expected to provide the source files packed into .zip archives. The amount of .zip files will differ according to the Application type (Data-Driven or Content-Driven), which is presented on the schema below:

Figure 36 Zip Archives Composure.

![](_page_48_Figure_6.jpeg)

There are three important things to bear in mind when creating the aforementioned .zip archives:

- All above files (besides extra application logic, JS, CSS, etc.) are mandatory.
- Make sure there is nothing between .zip file and source files (they should be placed in the root of the archive – meaning, that the files themselves are zipped, not their parent folder, if there's any).
- The file naming schema should be strictly observed:
  - For Extension: index.js and manifest.json.
  - For Widget: index.html and manifest.json.

NOTE: Avoid naming any file inside widget.zip "index.js", as unexpected behavior may occur.

You may already know that a PIRS is not only its source code (which is very important from a technical point of view), but also other assets (which are <span id="page-49-0"></span>very important from the marketing point of view). To sum it up, a complete Application package includes:

- Source code: extension.zip, widget.zip.
- Images: cover logo, icon for selection, icon for normal state, promotion image(s).
- Text: name, description title, description, content-provider.

## **6.3 Writing Your First VXT Extension (data & content-driven)**

#### 6.3.1 Overview

Since we already know the communication basics of WiNE API and are familiar with PIRS Types, we can start diving deeper into creating our first PIRS. We'll start from Extension (the leftmost component) and move our way gradually to the right, towards Property Panel.

Extension is a whole new concept when it comes to app development, unlike the Widget Component, which is a web application with extra spice added by WiNE API. Extension, on the other hand, is something that's mostly build with WiNE API. This Component is inherently and tightly connected with VXT Canvas and it is the only place it can live. Since Extension's composure is strictly defined by WiNE API, it is crucial to take your time to fully understand this Component. We already know from the previous Chapter, that this is where we select our Widget that we would like to see on canvas area (and later on a screen). But how do we make the Widgets appear in the sidebar in the first place? How do we define their categories? How can we customize User experience and display only the Widgets that are tailored to their needs, while hiding the ones that are not useful at the moment? Or – in data-driven applications – how do we display Metadata in the language selected by the User?

These are the questions that we'll provide answers for in this Chapter, but we'll not limit ourselves to that – prepare for a deep dive into Extension!

As we have discussed, WiNE API requires that all communication between VXT and your Application goes through a Channel. Once a Channel is opened, it implements two methods: one for sending information to VXT (.publish), and one for receiving information (.subscribe).

<span id="page-50-0"></span>From a birdseye perspective, an Extension is built in the following way:

- •Open a channel
- Subscribe (listen for):
  - In data-driven and content-driven Application: User interactions in Settings
  - In content-driven Application: Widget orientation changes and keywords searches
- Publish:
  - In data-driven Application: metadata
  - In content-driven Application: list of Widgets and their categories (array of content objects and array of categories)

But before we start our development, we need to understand which file controls which element of the UI.

In content-driven application, the schema can be presented as follows:

Extension Files (content-driven). Figure 37

![](_page_50_Figure_13.jpeg)

For data-driven application the schema can be presented as follows:

<span id="page-51-0"></span>Extension Files (datadriven). Figure 38

![](_page_51_Figure_4.jpeg)

In this Chapter, we'll focus on the content of index.js file.

#### 6.3.2 Events

Let's investigate deeper, how to communicate with VXT using WiNE API in our Extension, and what information we can receive:

Table 17 Basics of Subscribe (extension).

|       | Subscribe - Basics                                                                                                                                                                                                                                                                                                                                           |                                                                                          |  |  |
|-------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|--|--|
| Event | Description                                                                                                                                                                                                                                                                                                                                                  | How to subscribe?                                                                        |  |  |
| get   | This Event fires when User clicks "Save" in Settings, or (if<br>an Application doesn't use them), when the App is opened.<br>It can be thought of as an initial Event.<br>It also fires whenever User types in something in the<br>search bar at the top, or switches orientation using the<br>Widget orientation filter on the left side of the search bar. | channel.subscribe("get", (response) => {<br>//do something with received response<br>}); |  |  |

<span id="page-52-0"></span>Table 18 Subscribe - Deep Dive (extension).

|       | Subscribe - Deep Dive |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                               |  |
|-------|-----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Event | Response types        | Description of response                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                | Full response - example                                                                                                                                                                                                       |  |
| get   | contents<br>metadata  | "type": //VXT Canvas requests "contents" (in<br>case of content-driven Apps) or "metadata" (in<br>case of data-driven Apps)<br>"payload":<br>{<br>"searchQuery": //whatever has been typed into<br>the search bar at the top of the Sidebar<br>"orientation": //widget orientation selected by<br>User (default is "landscape", can be switched to<br>"portrait")<br>"id": //unique identifier tied to User's VXT<br>Workspace<br>// Settings selections – written in "id": "value"<br>format<br>"subscription": information about VXT<br>subscription | {<br>"type":"contents",<br>"payload":<br>{<br>"searchQuery":"",<br>"orientation":"landscape",<br>"id":"vxt",<br>"settingsLang":"English",<br>"subscription":<br>{<br>"requester":"canvas",<br>"status":"trial"<br>}<br>}<br>} |  |

Table 19 Basics of Publish (extension).

|       |                                                                                                                     | Publish - Basics |                                                                              |
|-------|---------------------------------------------------------------------------------------------------------------------|------------------|------------------------------------------------------------------------------|
| Event | How to publish?                                                                                                     | Response type    | Response payload                                                             |
| get   | channel.publish("data", {<br>type: " <response type=""> ",<br/>payload: {<br/>//payload required for spe</response> | contents         | An array of content objects and an<br>array of categories (strings/objects). |
|       | cific response type<br>}<br>});                                                                                     | metadata         | An array of metadata objects.                                                |

<span id="page-53-0"></span>Table 20 Publish - Deep Dive (extension).

![](_page_53_Figure_3.jpeg)

[More information on how to define content \(myContent\), categories \(myCategories\) can](#page-54-0) [be found in the sections below – "Content and Categories \(content-driven only\)".](#page-54-0) 

[A complete metadata \(myMetadata\) properties reference can be found in Chapter "WiNE](#page-132-0) [API Reference".](#page-132-0)

#### <span id="page-54-0"></span>6.3.3 Content and Categories (content-driven only)

Take your time to familiarise yourself with the following informations when it comes to Content (Widgets) as it is a key Component of a Content-Driven PIRS. Content objects are nothing less than graphical representation of Widgets available in your Application. We can think of Content as a part of code, whereas Widgets would be a part of UI. You may remember from previous Chapters that there is only one index.html, but there are multiple customization options thereof, and these are passed to VXT as Content.

#### Content

Content is a configuration object that consists of key – value pairs. Every single object is then later rendered as a single Widget (or, to be more specific – its thumbnail). More information on how to define Content objects is presented in the Tables below:

Table 21 Content Object - Description.

| Content Object   |                                                                                                                                                                                       |                                                                                                                                                                                        |                                                                                                                       |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Key              | Description                                                                                                                                                                           | Supported Values                                                                                                                                                                       | Example                                                                                                               |
| resourceType     | Type of resource – information to VXT<br>whether it should display a content-object as a Widget, or as a Folder.                                                                      | string<br>Options:<br>• "content"<br>• "folder"                                                                                                                                        | resourceType:<br>"CONTENT"<br>resourceType:<br>"FOLDER"                                                               |
| resourceId       | An identifier of a particular Widget.                                                                                                                                                 | string                                                                                                                                                                                 | resourceId:<br>"myWidget-1"                                                                                           |
| resourceName     | Text shown on mouse hover over the<br>Widget.                                                                                                                                         | string                                                                                                                                                                                 | resourceName:<br>"Demo"                                                                                               |
| resourceSize     | Optional parameter for future WINE<br>API development.                                                                                                                                | string                                                                                                                                                                                 | resourceSize: ""                                                                                                      |
| thumbnailPath    | A path to resource (picture) that you<br>wish to use as Widget Thumbnail - note<br>that it itself doesn't determine what is<br>going to be displayed as Widget inside<br>Canvas Area. | string<br>Should be an absolute path<br>to resource hosted on an<br>external server.                                                                                                   | thumbnailPath:<br>"https://example.com/picture.<br>jpg"                                                               |
| isLandscape      | Used for filtering Content by<br>Orientation.                                                                                                                                         | boolean                                                                                                                                                                                | isLandscape: true                                                                                                     |
| Content Object   |                                                                                                                                                                                       |                                                                                                                                                                                        |                                                                                                                       |
| category         | This field defines, in which Category<br>the Content object will appear in UI.                                                                                                        | string<br>Should be an existing<br>Category.                                                                                                                                           | category: "Real Estate"                                                                                               |
| orientation      | Used for filtering Content by<br>Orientation.                                                                                                                                         | string<br>Options:<br>• "landscape"<br>• "portrait"                                                                                                                                    | orientation:<br>"landscape"                                                                                           |
| viewEdit         | Used for filtering Content by<br>Orientation.                                                                                                                                         | Object which implements a<br>"message" property, which<br>takes string as a value. This<br>value will be displayed as an<br>instruction for User once the<br>interactivity is enabled. | viewEdit:<br>{ message: "Click the button to<br>display extra information" }                                          |
| allowOutOfCanvas | Defines, whether Widget should be<br>allowed to be moved out of canvas<br>area.                                                                                                       | boolean                                                                                                                                                                                | allowOutOfCanvas: false                                                                                               |
| keywords         | Used for filtering Content by Keywords<br>through Search Bar.                                                                                                                         | Used for filtering Content by<br>Keywords through Search<br>Bar.<br>string                                                                                                             | keywords:<br>"demo, english, inside"                                                                                  |
| config           | Object with an array of configuration<br>objects.                                                                                                                                     | Object with an array of<br>configuration objects.                                                                                                                                      | config: {<br>Style: [<br>{<br>type: "message",<br>id: "myMessage",<br>value: "Style your Widget"<br>},<br>…<br>]<br>} |
| children         | Property handled only when<br>resourceType is "folder". Defines,<br>what's inside the folder.                                                                                         | An array of content objects<br>or folder objects.                                                                                                                                      | Children: [<br>{<br>resourceType: "CONTENT",<br>resourceId:<br>"myMessage",<br>…<br>},<br>…<br>]                      |

#### An Example of entire content-object can look as follows.

<span id="page-56-0"></span>Table 22 Content Object – Example (resourceType: "CONTENT").

![](_page_56_Figure_4.jpeg)

Table 23 Content Object - Example (resourceType: "FOLDER").

![](_page_56_Figure_6.jpeg)

#### resourceType: "FOLDER"

```
 thumbnailPath: "https://cdn.pixabay.com/house2.
jpg",
 isLandscape: true,
 category: "Hello World",
 orientation: "landscape",
 allowOutOfCanvas: false,
 keywords: "demo, Hello World"
 {
 resourceType: "CONTENT",
 resourceId: "folder-content-2",
 resourceName: "Child 2",
 thumbnailPath:
"https://cdn.pixabay.com/house3.jpg",
 isLandscape: true,
 category: "Hello World",
 orientation: "landscape",
 viewEdit: { 
 message: "Click the button to display extra
information" 
 allowOutOfCanvas: false,
 keywords: "demo, Hello World",
 config: {
 Style: [
 {
 type: "message",
 id: "myMessage",
 value: "Style your Widget"
 }
 ]
 }
 ]
 }
```

![](_page_57_Picture_4.jpeg)

#### Categories

Now that we have Content covered, let's move to key information when it comes to understanding Categories.

First, you need to think about how you would like to divide your Widgets. You can display all of your Widgets under one category, or divide them into multiple categories. You can even define multiple categories but publish only some of them, based on User's selections in your PIRS Settings – we'll discuss conditional publishing in the next section of this Chapter. When you come up with an idea about how to group your Widgets, you should begin actually defining the Categories, with respect to WiNE API standards.

Note that when defining Content (using content objects), in parameter named "category" we can only specify within which already existing Category we would like given Widget to land in the UI. It is time to create the places we have referred to – we do this by creating an array of objects, where each of them represents a Category and has got two keys:

- name: the name of the Category
- displayMode: its value determined, whether Widgets within a given Category should be displayed as a Grid or as a Carousel.

NOTE: If we keep the number of Widgets as 2 and set displayMode to Carousel, we will see the following message in the browser console:

There are no slides to show. So the carousel won't be re-rendered

Option 'items' in your options is equal to the number of slides. So the
navigation got disabled

and the carousel will not show up.

<span id="page-59-0"></span>Table 24 Categories - Display Mode

![](_page_59_Figure_3.jpeg)

NOTE: There is also an option to define category as a string. In such case, provide only the category name – display mode will be by default set to "carousel".

Table 25 Methods of Defining Categories.

| Methods of Defining Categories |                                                                                                                                                                |
|--------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Method                         | Example                                                                                                                                                        |
| Object                         | const myCategories = [<br>{<br>name: "Real Estate",<br>displayMode: "carousel"<br>},<br>{<br>name: " Propiedad Inmobiliaria",<br>displayMode: "grid"<br>}<br>] |
| String                         | const myCategories = ["Real Estate", " Propiedad Inmobiliaria"]                                                                                                |

#### <span id="page-60-0"></span>6.3.4 Conditional publishing

Every time User makes a selections in the Settings panel, changes Widget orientation, or types in something into the search box, Extension will receive a new "get" event with information about current User preferences regarding these three properties (Settings selections – if your PIRS uses Settings, orientation and search query). It is Extension's responsibility (and yours – as a PIRS Developer) to implement correct handling of Settings and orientation selections, as well as of searching through your Widgets using keywords.

#### Settings filtering

If your Application uses Settings, you can decide, which Widgets and what Categories (or what Metadata – for Data-Driven App) will be displayed, based on User's preferences. The simplest way of implementing it (for showcase purposes only, as real-life code is much more complicated than any demo) would be having a separate set of a Widgets list for every Settings option (or at least update content object properties) – or a separate set of Metadata, in case of Data Driven Applications.

A simplified example for Content Driven App can look as follows:

![](_page_60_Figure_7.jpeg)

Figure 39 Settings filtering for Content Driven Application.

NOTE: In this example myEnglishContent has 3 (landscape) Widgets, but since displayMode is set to "Carousel", the third Widget is hidden and will be displayed when User clicks the arrow visible on mouse hover over the Widgets, or when they click "Show more".

NOTE II: Initial "orientation" value returned in a "get" event is always "landscape".

```
const channel = $vxt.createChannel($vxtSubChannelId);
let myEnglishCategories = [
 {
      name: "Real Estate",
      displayMode: "carousel"
 }
let mySpanishCategories = [
 {
       name: "Propiedad Inmobiliaria",
       displayMode: "grid"
 }
let myEnglishContent = [
 {
 resourceType: "CONTENT",
 resourceName: "Inside",
 thumbnailPath:
 "https://images.com/photo.jpg",
 isLandscape: true,
 category: "Real Estate",
 orientation: "landscape",
 keywords: "demo, english, inside",
 allowOutOfCanvas: true,
 config: getConfig("English", "1")
```

```
 {
 resourceType: "CONTENT",
 resourceId: "2",
 resourceName: "Outside",
 thumbnailPath: 
 "https://cdn.pixabay.com/photo/2022/01/30/19/46/school-6982073_1280.jpg",
 isLandscape: true,
 category: "Real Estate",
 viewEdit: {
 message: "Click the button to display extra information"
 orientation: "landscape",
 keywords: "demo, english, outside",
 allowOutOfCanvas: false,
 config: getConfig("English", "2"),
 {
 resourceType: "CONTENT",
 resourceId: "3",
 resourceName: "Balconies",
 thumbnailPath: 
 "https://images.com/photo2.jpg",
 isLandscape: true,
 category: catName,
 orientation: "landscape",
 keywords: "demo, english, outside",
 allowOutOfCanvas: false,
 config: getConfig("English", "3"),
 {
 resourceType: "CONTENT",
 resourceId: "4",
 resourceName: "Balconies",
 thumbnailPath: 
 "https://images.com/photo2.jpg",
 isLandscape: false,
 category: "Real Estate",
 orientation: "portrait",
 keywords: "demo, english, outside",
 allowOutOfCanvas: false,
 config: getConfig("English", "4"),
 }
 ]
```

```
let mySpanishContent = [{
 resourceType: "CONTENT",
 resourceId: "4",
 resourceName: "Demo",
 thumbnailPath:
 "https://images.com/photo3.jpg ",
 isLandscape: true,
 category: "Propiedad Inmobiliaria",,
 orientation: "landscape",
 keywords: "demo, spanish",
 config: getConfig("Español", "5"),
 }]
 channel.subscribe("get", (response) => {
      let finalContent;
      let finalCategories;
// SETTINGS FILTERING
 switch (response.payload.radioLang){
 case "English":
                 finalContent = myEnglishContent;
                 finalCategories = myEnglishCategories;
 case "Español":
                 finalContent = mySpanishContent;
                 finalCategories = mySpanishCategories;
                 finalContent = myEnglishContent;
                 finalCategories = myEnglishCategories;
      }
       channel.publish("data", {
 type: "contents",
 payload: {
 categories: finalCategories;
 content: finalContent;
 }
 });
 });
```

#### A simplified example for Data Driven App can look as follows:

Figure 40 Settings Filtering for Data Driven Application.

<span id="page-64-0"></span>![](_page_64_Figure_4.jpeg)

```
const channel = $vxt.createChannel($vxtSubChannelId);
const myEnglishMetadata = [
type:"header",
const mySpanishMetadata = [
type:"header",
title:"¡Hola!"
channel.subscribe("get", (response) => {
let finalMetadata;
switch (response.payload.radioLang){
 case "English":
                   finalMetadata = myEnglishMetadata;
        case "Español":
```

```
finalMetadata = mySpanishMetadata;
                  finalMetadata = myEnglishMetadata;
 channel.publish("data", {
 type: "metadata",
 payload: finalMetadata
 });
 });
```

#### Orientation filtering (content-driven only)

If your Application supports both Portrait and Landscape Orientations, it is crucial that it is communicated to Users. As we know, Users can filter Widgets based on that condition using the "filter" button on the right side of search box. Default orientation is always "landscape" and when User selects "portrait" Orientation, Content must be re-published.

If we add orientation filtering to our previous example (regarding Content Driven Apps), it will look as follows:

Figure 41 Orientation Filtering.

![](_page_65_Figure_7.jpeg)

NOTE: In this example myEnglishContent has 3 (landscape) Widgets, but since displayMode is set to "Carousel", the third Widget is hidden and will be displayed when User clicks the arrow visible on mouse hover over the Widgets, or when they click "Show more".

NOTE II: Initial "orientation" value returned in a "get" event is always "landscape".

```
channel.subscribe("get", (response) => {
       let finalContent;
let finalCategories;
// SETTINGS FILTERING
 switch (response.payload.radioLang){
 case "English":
                   finalContent = myEnglishContent;
                   finalCategories = myEnglishCategories;
 case "Español":
                   finalContent = mySpanishContent;
                   finalCategories = mySpanishCategories;
                   finalContent = myEnglishContent;
                   finalCategories = myEnglishCategories;
       }
//ORIENTATION FILTERING
 finalContent = finalContent.filter(widget => widget.orientation === response.payload.orientation)
        channel.publish("data", {
 payload: {
 categories: finalCategories,
 content: finalContent
 }
 });
 });
```

#### <span id="page-67-0"></span>Search Query filtering (content-driven only)

Apart from Settings and Orientation filtering, VXT Canvas also gives Users the possibility to filter Widgets by Keywords (for example, if they only want to see Widgets for marketing info display). Initial Search Query is always empty (""), and when User types something in the Search Box above Widgets (and presses "Enter"), Content must be re-published.

If we add search query filtering, the outcome will look like presented below:

Figure 42 Search Query Filtering.

![](_page_67_Figure_6.jpeg)

NOTE: In this example myEnglishContent has 3 (landscape) Widgets, but since displayMode is set to "Carousel", the third Widget is hidden and will be displayed when User clicks the arrow visible on mouse hover over the Widgets, or when they click "Show more".

NOTE II: Initial "orientation" value returned in a "get" event is always "landscape".

```
channel.subscribe("get", (response) => {
      let finalContent;
      let finalCategories;
```

```
// SETTINGS FILTERING
      switch (response.payload.radioLang){
      case "English":
                  finalContent = myEnglishContent;
                  finalCategories = myEnglishCategories;
      case "Español":
                  finalContent = mySpanishContent;
                  finalCategories = mySpanishCategories;
                  finalContent = myEnglishContent;
                  finalCategories = myEnglishCategories;
       //ORIENTATION FILTERING
 finalContent = finalContent.filter(widget => widget.orientation === response.payload.orientation)
       //SEARCH QUERY FILTERING
 if (response.payload.searchQuery !== ""){
 finalContent = finalContent.filter(widget => widget.keywords.indexOf(response.payload.searchQuery) !==
-1)
 }
        channel.publish("data", {
 type: "contents",
 payload: {
 categories: finalCategories;
 content: finalContent;
 }
 });
 });
```

## **6.4 Writing Your First VXT Widget (content-driven only)**

#### 6.4.1 Overview

Widget is the content that is displayed first on canvas area in VXT Canvas, and then on the screen in VXT Player, as a Canvas content. It is launched (loaded onto canvas area) when User clicks on its graphical representation (thumbnail) in Extension, in the left sidebar. If an App features a Property Panel, then the <span id="page-69-0"></span>Widget is subject to various modifications through elements of Property Panel made by the end User. Then, the project is saved in VXT CMS and can be published to the screen. Of course, the project can be later modified and/ or deleted. We can think of the Widget as the essence of your Application.

Since Widget is a web application at its core, its creation is far less complicated than the creation of Extension. It still, however, requires the use of WiNE API. From the birdseye perspective Widget is built in the following way:

- •Open a channel.
- Subscribe (listen for):
  - Configuration selections coming from Property Panel (and other useful information),
  - Playstates,
  - Vxtstates.
- Make your Widget/Application respond to received information (configuration selections, playstates, vxtstates) – for example, change color of the text, pause video content or save some data in your database – the implementation of this part is completely up to you, no WiNE API is involved in it.
- Publish:
  - Toast message in VXT Canvas UI,
  - New Manifest update the elements of Property Panel.

But before we start our development, we need to understand which file controls which element of the UI:

Figure 43 Widget Files.

![](_page_69_Figure_15.jpeg)

In this Chapter, we'll focus on the content of main.js file.

#### 6.4.2 Events

<span id="page-70-0"></span>Table 26 Basics of Subscribe (widget).

| Subscribe - Basics |                                                                                                                                       |                                                                                           |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Event              | Description                                                                                                                           | How to subscribe?                                                                         |
| config             | Information about configuration properties' states<br>(state of Property Panel and the hidden property), and<br>Widget's instance ID. | channel.subscribe("config", (response) => { // do something with received response });    |
| playstate          | Information about the state of playing the Widget (both<br>in VXT Canvas and VXT Player).                                             | channel.subscribe("playstate", (response) => { // do something with received response }); |
| vxtstate           | Information about VXT Canvas Project.                                                                                                 | channel.subscribe("vxtstate", (response) => { // do something with received response });  |

Table 27 Subscribe - Deep Dive (widget).

| Subscribe - Deep Dive |                   |                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                              |
|-----------------------|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Event                 | Response<br>Types | Description of Response                                                                                                                                                                                                                                                                                                                                                                              | Full Response - Example                                                                                                                                                                                                      |
| config                | Type not used     | {<br>"theme": // for future VXT development<br>"data": // Property Panel configuration denoted as:<br>{<br>" <tab name="">": [<br/>{ "<id>": "<value>" },<br/>…<br/>],<br/>…<br/>}<br/>"subscription": // info about VXT subscription<br/>"id": // unique identifier tied to User's workspace<br/>"widgetId": // unique identifier for Widget's instance on<br/>canvas area<br/>}</value></id></tab> | {"theme": {},<br>"data": {<br>"Configuration": [{<br>"colorPalette":"***",<br>"limitedOffers":"#e66465"<br>}]<br>},<br>"subscription": {"requester":<br>"canvas", "status":"trial"},<br>"id":"vxt",<br>"widgetId":"vxt"<br>} |
|                       |                   |                                                                                                                                                                                                                                                                                                                                                                                                      |                                                                                                                                                                                                                              |
| playstate             | ready             | This type of playstate fires when Widget is loaded ; upon<br>receiving this playstate message the Widget prepares<br>content to be played in next lifecycle Event.                                                                                                                                                                                                                                   | {"type": "ready", "payload": {}}                                                                                                                                                                                             |
|                       | play              | This type of playstate fires when Widget is loaded and<br>played; upon receiving this playstate message the Widget<br>starts displaying its content.                                                                                                                                                                                                                                                 | {"type": "play", "payload": {}}                                                                                                                                                                                              |
|                       | hold              | This type of playstate fires when VXT Player exit<br>confirmation pop-up is displayed (when someone clicks<br>"info" on the remote, then selects "exit" on the right<br>panel); upon receiving this playstate message the Widget<br>pauses displaying the content and renders the default UI<br>of the Widget.                                                                                       | {"type": "hold", "payload": {}}                                                                                                                                                                                              |
|                       | resume            | This type of playstate fires when user clicks "cancel" in<br>the aforementioned confirmation popup; upon receiving<br>this playstate message the Widget resumes displaying<br>the content and hides the default UI.                                                                                                                                                                                  | {"type": "resume", "payload": {}}                                                                                                                                                                                            |
|                       | stop              | This type of playstate fires when User discards project /<br>deletes Widget / the playing is stopped - upon receiving<br>this playstate message the Widget should finish playing<br>content, close communication, disconnect from external<br>sources, stop timers and close platform APIs.                                                                                                          | {"type": "stop", "payload": {}}                                                                                                                                                                                              |
| vxtstate              | new               | This type of vxtstate fires when User clicks "New" in VXT<br>Canvas (either after saving the project, or discarding the<br>project completely without saving).                                                                                                                                                                                                                                       | {"type": "new", "payload": {}}                                                                                                                                                                                               |
|                       | save              | This type of vxtstate fires when User clicks "Save" or "Save<br>as" in VXT Canvas. It indicates that the project might be<br>later displayed on Screen.                                                                                                                                                                                                                                              | {"type": "save", "payload": {}}                                                                                                                                                                                              |
|                       | preview           | This type of vxtstate fires when User clicks "Preview" in<br>VXT Canvas.                                                                                                                                                                                                                                                                                                                             | {"type": "preview", "payload": {}}                                                                                                                                                                                           |

<span id="page-72-0"></span>Table 28 Basics of Publish (widget).

| Publish - Basics |                                                                                                                                                      |                                     |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Event            | How to publish?                                                                                                                                      | Response Type                       | Response Payload                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| toastMessage     | channel.publish("toastMes-<br>sage", {<br>type: " <toast message<br>type> ",<br>payload: {<br>message: " <message to<br>display> "<br>}<br>})        | info<br>warning<br>error<br>success | Message to display inside the toast<br>pop-up.                                                                                                                                                                                                                                                                                                                                                                                                        |
| data             | channel.publish("data", {<br>type: "widgetManifest",<br>payload: {<br>" <Tab Name> ": [<br>{<br>// configuration object<br>},<br>...<br>]<br>}<br>}) | widgetManifest                      | New Property Panel definition.<br>If specified tab name doesn't exist,<br>it will be added, together with the<br>elements specified in its array.<br>If it exists, VXT will check if the<br>elements specified in the array are<br>to be updated, or added anew.<br>To update existing elements, use the<br>id and the properties that should be<br>changed.<br>To add new elements, write the<br>full configuration object and give it<br>unique id. |

<span id="page-73-0"></span>Table 29 Publish - Deep Dive (widget).

![](_page_73_Figure_3.jpeg)

![](_page_74_Figure_2.jpeg)

#### <span id="page-75-0"></span>6.4.3 Making your Widget interactive in VXT Canvas

By default, in VXT Canvas, Widget dragged and dropped onto canvas area is not interactive, due to the context it's being put in. It means that if your Widget contains any buttons or input boxes, they won't be accessible to the User in VXT Canvas (except for the Preview, where the context changes and Widget is displayed as any other web content, as a top layer – the same is applicable to VXT Player).

However, there is a way to make your Widget interactive in canvas area.

As you might remember, when defining the list of Widgets (content) in Extension, you can use a property called "viewEdit".

```
 resourceType: "CONTENT",
 resourceId: "1",
 resourceName: "Demo",
 resourceSize: "",
 thumbnailPath: "",
 isLandscape: true,
 category: "Demo",
 orientation: "landscape",
 viewEdit: { //this property enables Widget's interactivity
 message: "some extra message (guidance for user) to display at the top"
 keywords: "demo"
```

If it is present and has a valid value, when the Widget that's carrying such property (once dragged and dropped onto canvas area) will have a yellow, clickable corner:

Figure 44 View Mode Flag.

![](_page_75_Picture_9.jpeg)

When the corner is clicked, the message (additional guide for User) will be displayed…

<span id="page-76-0"></span>Figure 45 Edit Mode Message.

![](_page_76_Picture_4.jpeg)

 … and if you have any interactive elements in your Widget, they will become clickable.

This functionality is often used with publishing Manifest – based on User interactions with the Widget, we can update Property Panel, for example, to enable or disable some elements, hide them or show.

#### 6.4.4 Distinguishing between Widgets

There are two concepts to join together when it comes to Extension and Widget. We already know that we can have multiple Widgets in our Extension (for example, to give our Users the opportunity to choose from various templates).

How can it be achieved if there is only one index.html file?

In order to answer this question and fully grasp these two concepts, we need to understand, what a Widget in Extension is.

These thumbnails are not references to separate index.html files – these are custom configuration objects. Their configuration, if declared correctly, will be communicated to your Widget's JS file, as a response of a "config" event. This way, you will be able to decide, which content should be displayed on canvas area (for example by embedding a correct iframe source, or otherwise rendering the content).

This is where the hidden property comes in handy. It should be placed inside the "config" property when defining content object, together with other Property Panel elements.

[To learn more about configuration objects and the hidden property, please refer to](#page-78-0) ["Creating Your First VXT Widget Manifest \(JSON\) File \(content-driven only\) Chapter"](#page-78-0) [and "WiNE API Reference" Section.](#page-132-0)

A simplified schema of the hidden property concept can be presented in the following way:

<span id="page-77-0"></span>Figure 46 Hidden Property Concept.

![](_page_77_Figure_4.jpeg)

## **6.5 Creating Your First VXT Extension Manifest (JSON) File (data & content-driven)**

As we already know, a Manifest file is made of an array of configuration objects.

[A complete list of configuration objects \(with examples\) is presented in "WiNE API](#page-132-0) [Reference" Section.](#page-132-0)

When it comes to Extension's Manifest, it defines what's displayed in PIRS Settings.

An important thing to bear in mind is that we cannot use all the configuration objects in Settings (type: img and type: gridImage can be used only in Property Panel).

In our example (language switcher), the manifest JSON looks like this:

```
 "type": "message",
 "id": "welcome",
 "value": "Welcome to Real Estate Application"
},
 "type": "radio",
```

```
 "id": "settingsLang",
 "caption": "Please, select your language:",
 "value": "English",
 "list": ["English", "Español"]
}]
```

And the outcome in the UI is:

Figure 47 Example Settings.

![](_page_78_Picture_5.jpeg)

Note that even though we made our App support two languages, the Settings part will always be displayed in English (or in whatever language we write configuration objects' displayable elements). This manifest cannot be dynamically updated.

## **6.6 Creating Your First VXT Widget Manifest (JSON) File (content-driven only)**

In order to understand the role of Widget's Manifest (JSON) File, we must be familiar with the role of Extension and content objects. Now we know that in Content Driven App's Extension we have a list of Widgets (published as a value of "content" property in payload). Every Widget can have its own customization options, so its own version of Property Panel. We can decide, however, that all Widgets should have the same Property Panel. Finally, we can conclude, that the best option for our Application would be if all of our Widgets had some common elements of Property Panel, and some of their own. This is where the concepts of Manifest and "config" property of individual content object come together.

Let's examine all three situations, starting with the simplest scenario – when we use only one Widget, so our App will have only one version of Property Panel. In this case, we don't need to use the "config" property when defining our content object and we can rely solely on Manifest.

<span id="page-79-0"></span>Figure 48 Property Panel (manifest).

![](_page_79_Figure_3.jpeg)

In this example, the Manifest looks like this:

```
 "Configuration":[
 {
 "type":"color",
 "id":"colorPalette",
 "caption":"Choose your color",
 "value":"#e66465"
 {
 "type":"accordion",
 "id":"acc",
 "caption":"Select your preferences",
 "list":[
 {
 "type":"radio",
 "id":"radioSelectStyle",
 "caption":"Select a layout style.",
 "list":[
 "Grid",
```

```
 ],
 "value":"Grid"
 {
 "type":"toggle",
 "id":"toggleTheme",
 "caption":"Dark Mode",
 "value":true
 }
 ]
 {
 "type":"text",
 "id":"inputZipCode",
 "caption":"Please input your ZIP code",
 "value":"",
 "multiline": true,
 "charactersLimit": 5,
 "label":"Zip code"
 {
 "type":"number",
 "id":"inputFontSize",
 "caption":"Please input size of font.",
 "value":16,
 "label":"Font",
 "min":5,
 "max":25,
 "numericType":"float",
 "units":"px"
 }
 ]
}
```

Second situation, similar to the one above is when we want to have multiple Widgets, but all of them should have exactly the same Property Panel. In this case, we need to use the "config" property in our Extension to pass an ID of individual Widget, so that we can detect in our Widget's JS code, which one of them had been selected by the User (for example, if our Widgets act as templates, with differing layouts).

<span id="page-81-0"></span>Figure 49 Property Panel (manifest and hidden).

![](_page_81_Figure_3.jpeg)

Since we already know the "config" value from studying the schema above, it's time now to have a look inside the Manifest file:

```
{
 "Configuration":[
 {
 "type":"color",
 "id":"colorPalette",
 "caption":"Choose your color",
 "value":"#e66465"
 {
 "type":"accordion",
 "id":"acc",
 "caption":"Select your preferences",
 "list":[
 {
 "type":"radio",
 "id":"radioSelectStyle",
 "caption":"Select a layout style.",
 "list":[
 "Grid",
 ],
 "value":"Grid"
```

```
 {
 "type":"toggle",
 "id":"toggleTheme",
 "caption":"Dark Mode",
 "value":true
 }
 ]
 {
 "type":"checkbox",
 "id":"checkNotHuman",
 "caption":"Im not a human",
 "value":true
 {
 "type":"url",
 "id":"urlVideo",
 "caption":"Log In",
 "value": "https://myApp.com/login",
 "openType":"dialog",
 "dialogPosition": {
 "x": 10,
 "y": 10
 "dialogSize":{
 "width":560,
 "height":315
 "dialogAuthValidation": "https://myAppBackService.com/getToken"
 }
 ]
```

Third situation is when we want our App to support multiple Widgets and some of them should have their own customization options, as well as a common part of Property Panel shared across all Widgets. In this case, we also need to use both "config" property in our Extension, as well as manifest. json. This time, however, the "config" property's value will be more complex than in the previous example.

<span id="page-83-0"></span>Figure 50 Property Panel (common and separate).

![](_page_83_Figure_3.jpeg)

In this example, the configForWidget1 and configForWidget2 variables look like this:

```
const configForWidget1 = {
 Configuration: [
 {
 type:"time",
 id:"time24",
 caption:"Choose a time for meeting",
 value:"13:30",
 format:"HH:MM",
 size:"small",
 position:{
 x:0,
 }
 {
 type:"url",
 id:"urlVideo",
 caption:"Log In",
```

```
 value: "https://myApp.com/login",
 openType:"dialog",
 dialogPosition: {
 x: 10,
 y: 10
 },
 dialogSize:{
 width:560,
 height:315
 dialogAuthValidation: "https://myAppBackService.com/getToken"
 }
 ]
const configForWidget2 = {
 Configuration: [
 {
 type:"text",
 id:"inputZipCode",
 caption:"Please input your ZIP code",
 value:"",
 multiline: true,
 charactersLimit: 5,
 }
 ]
```

And manifest.json is composed in the following way:

```
 "Configuration":[
 {
 "type":"color",
 "id":"colorPalette",
 "caption":"Choose your color",
 "value":"#e66465"
 {
 "type":"accordion",
 "id":"acc",
 "caption":"Select your preferences",
```

```
 "list":[
 {
 "type":"radio",
 "id":"radioSelectStyle",
 "caption":"Select a layout style.",
 "list":[
 "Grid",
 ],
 "value":"Grid"
 {
 "type":"toggle",
 "id":"toggleTheme",
 "caption":"Dark Mode",
 "value":true
 }
 ]
 }
 ]
```

Fourth scenario was presented in the Extension's example in this Guide, where we want to support two language versions. Even if we decide that English Widgets should have a part of Property Panel in common, the Property Panel for Spanish version will be completely different (the elements will be written in Spanish). In this case, we cannot have any common Property Panel, therefore our manifest.json will be empty {} and the entire Property Panel will be defined and passed in Extension, inside a "config" property of each content object.

<span id="page-86-0"></span>Figure 51 Property Panel (separate only).

![](_page_86_Figure_3.jpeg)

In this example, the getConfig() function looks like this:

```
function getConfig(language, id) {
 switch (language) {
 case "English":
 return {
 Style: [
 {
 type: "text",
 id: "titleText",
 caption: "Type in your title",
 value: "Welcome to Real Estate",
 label: "Type in..."
 {
 type: "color",
 id: "bgColor",
```

```
 caption: "Select title background color",
 value: "#000000"
 {
 type: "color",
 id: "titleColor",
 caption: "Select title color",
 value: "#ffffff"
 {
 type: "hidden",
 id: "selectedWidget",
 value: id
 }
 ]
 }
 case "Español":
 return {
 Estilo: [
 {
 type: "text",
 id: "titleText",
 caption: "Escribe tu título",
 value: "Bienvenido a la aplicación inmobiliaria",
 label: "Escribe..."
 {
 type: "color",
 id: "bgColor",
 caption: "Seleccione el color de fondo del título",
 value: "#000000"
 {
 type: "color",
 id: "titleColor",
 caption: "Seleccione color del título",
 value: "#ffffff"
 {
 type: "hidden",
 id: "selectedWidget",
 value: id
 }
 ]
 }
 }
```

<span id="page-88-0"></span>And Manifest is empty JSON {}.

[A complete list of configuration objects \(with examples\) is presented in "WiNE API](#page-132-0) [Reference" Section.](#page-132-0)

## **6.7 Using SSSP or TEP API's in Your PIRS (content-driven only)**

If you are Samsung SSSP/TEP Partner, you are most likely familiar with the concept that is this Chapter's title. But don't leave just yet, as we'll talk about how you can connect your existing SSSP/TEP Solution with PIRS – or rather, how you can turn your SSSP/TEP Application into a PIRS. However, if you are new to this topic, let us briefly explain it to you.

Samsung Smart Signage Platform Applications and Tizen Enterprise Platform Applications are applications that utilize various API's that give access and can communicate with the SoC of Tizen Screens. They are usually created within a tool called Tizen Studio, they must be signed with a proper certificate and compiled to a wgt package, and when it comes to using the API's, appropriate privileges must be added to the configuration file. When running on a Tizen screen, they somewhat imitate native applications behavior.

More information about SSSP/TEP can be found here: [https://developer.](https://developer.samsung.com/smarttv/signage) [samsung.com/smarttv/signage](https://developer.samsung.com/smarttv/signage).

The main idea of using SSSP/TEP application as a PIRS is that you don't have to build the VXT application from scratch, even if you are using multiple SSSP/TEP API's. Usually, all it takes is:

- Testing, if the SSSP/TEP methods you wish to use are supported in VXT Player (which is where your PIRS will ultimately be displayed on LFD);
- Thinking about how you want the App to function within VXT Canvas UI, whether or not to use Settings and Property Panel – because now, your App will not only be visible on LFD, but also in our content creation tool – VXT Canvas, so the look and feel of all its components (settings, extension output, property panel) must be taken into consideration – not only the Widget;
- Adding a couple of WiNE API methods (create a channel, publish and subscribe)
- Remembering to observe the file structure (.zip archives, their composure and appropriate file naming)

It is important to note that even if you wish to use SSSP/TEP API's in your PIRS, you don't need to add any privileges or sign your App, or package it into a .wgt file – this part is already taken care of by VXT Player.

The concept of presenting SSSP/TEP in the context of PIRS Development can be summarized by the schema below:

<span id="page-89-0"></span>Figure 52 SSSP/TEP vs PIRS.

![](_page_89_Figure_5.jpeg)

## **6.8 What Happens Next**

After you've successfully designed and developed your PIRS, it is time for you to:

- •Upload your Application into VXT Developer Portal [you can learn](#page-90-0) [how to do it by studying the "Testing Your Application" Section](#page-90-0).
- Test your Application in VXT Canvas and VXT Player [you can learn](#page-90-0) [how to do it and check our recommendations when it comes to best practices](#page-90-0) [by studying the "Testing Your Application" Section](#page-90-0).
- Prepare Test Cases and apply for SQA [you can learn how to do it](#page-122-0) [by studying the "Navigating SQA Phases for Seamless PIRS Integration with](#page-122-0) [Samsung VXT CMS" Section](#page-122-0).

## <span id="page-90-0"></span>**7. Testing your Application**

Ensuring your VXT Application works as planned

## **7.1 Ways you can test your Application**

There are various ways you can test your Application.

- If your App uses an embedded URL (for example, as an iframe), you can test in on a Screen by uploading it as a Web Content.
- •On the topic of URL's, we also advise to test them in a web browser running the same web engine version as the target screen.
- You can also test your Application in VXT Canvas to validate its look and feel as a part of content creation system.
- In VXT Canvas, you can also Preview your Application, to obtain a rough idea of how your Application might look on a screen.
- You can also test your Application both on a virtual and a real screen.
- First and foremost, we'll discuss two methods of testing your PIRS Application as a whole:
- Through VXT Developer Portal.
- Through VXT Mock App using WiNE Development Server.

## **7.2 VXT Developer Portal**

This guide outlines how to upload your Application into VXT Developer Portal to be able to test its Components in VXT Canvas and send the Application to Review to initialize the commercialization process for your PIRS.

> NOTE: This method will not allow you to test your Application in VXT Player.

#### 7.2.1 Prerequisites

• Ensure Extension and Widget source files are zipped into two archives: extension.zip and widget.zip.

<span id="page-91-0"></span>• Zip only the source files (for extension.zip: manifest.json and index. js; for widget.zip: manifest.json, index.html and other source files), not the 'extension' and 'widget' folders.

7.2.2 Step One – Uploading your Application to VXT Developer Portal

- Navigate to VXT Developer Portal (https://developer.samsungvx.com).
- •Use the "+" button or click "Apps" and then click the "Create App" button:

Figure 53 Create App.

![](_page_91_Picture_7.jpeg)

![](_page_91_Picture_8.jpeg)

• Fill in all the required fields and click "Next":

Figure 54 App Info 1.

![](_page_91_Figure_11.jpeg)

<span id="page-92-0"></span>Figure 55 App Info 2.

![](_page_92_Picture_3.jpeg)

Figure 56 App Info3.

![](_page_92_Picture_5.jpeg)

•Upload Extension (extension.zip) and Widget (widget.zip) and click "Save":

<span id="page-93-0"></span>Figure 57 Upload extension.zip and widget.zip

![](_page_93_Picture_4.jpeg)

• Locate your Application entry and find the "View In Canvas" option under "three vertical dots" button – this will allow you to see your Application in VXT Canvas (VXT Canvas will open in a separate browser window, allowing you to install your Application straight away):

Figure 58 View In Canvas.

![](_page_93_Picture_7.jpeg)

NOTE: Your Application will be installed and available only in the newly opened VXT Canvas window – it will not be accessible to the public, or in a separate VXT Canvas window.

<span id="page-94-0"></span>

## **7.3 WiNE Development Server for PIRS Applications**

This guide outlines the key components and concepts for creating a Node. js server using Express to connect your Extension and Widget to VXT Mock Application, which will act as a "shell", hosting your PIRS Application.

This method will allow you to test your Application in VXT Player in early stages of App development.

> NOTE: Watermark will be applied to the Widget (both in VXT Canvas and VXT Player).

#### 7.3.1 Prerequisites

- Node.js is installed on your system.
- Chrome browser is installed on your system.

#### 7.3.2 Step One - Project Setup

- Create a new project directory.
- Initialize a new Node.js project.
- Install required dependencies: Express and CORS.

#### 7.3.3 Step One - Project Structure

Organize your project with the following structure:

```
app-dev-server/
├── public/
│ ├── extension/
│ │ ├── index.js
│ │ └── manifest.json
│ └── widget/
│ ├── index.html
│ └── manifest.json
├── config.json
├── package.json
└── server.js
```

#### <span id="page-95-0"></span>7.3.4 Step One - Configuration Files

#### package.json

Ensure your package.json includes:

- Correct project name and description.
- Express and CORS as dependencies.
- Main entry point set to server.js.

```
{
 "name": "app-dev-server",
 "version": "1.0.0",
 "description": "Server for PIRS development",
 "main": "server.js",
 "scripts": {},
 "author": "SRPOL",
 "dependencies": {
 "cors": "^2.8.5",
 "express": "^4.19.2",
 "path": "^0.12.7"
 }
```

#### config.json

Create a configuration file with the following settings:

- Port number.
- •HTTPS flag.
- Allowed domains for CORS.

```
 "port": 3001,
 "https": false,
 "allowedDomains": ["*"]
```

7.3.5 Step One - Server Implementation (server.js)

Implement the following features in your server:

- Express and Middleware Setup
  - Initialize Express.
  - Set up CORS middleware with configuration from config.json.

• Implement a logging middleware for request tracking.

#### • File System Operations

• Use the fs module to check for the existence of extension and widget folders.

#### • Route Handlers

- Root endpoint (/): Return information about available Extension and Widget.
- Extension endpoint (/extension): Return information about extension files.
- Widget endpoint (/widget): Return information about widget files.

#### • Static File Serving

• Serve static files from the public directory.

#### • Server Creation and Startup

- Create an HTTP server.
- Start the server on the specified port.

Example HTTP Server can look like presented below.

```
const express = require('express'),
 app = express (),
 cors = require('cors'),
 fs = require('fs'),
 path = require('path'),
 config = require('./config.json'),
 publicFolderPath = path.join(__dirname, 'public'),
 extensionFolderPath = path.join(publicFolderPath, 'extension'),
 widgetFolderPath = path.join(publicFolderPath, 'widget');
const corsConfig = {
 origin: config.allowedDomains,
};
app.use(cors (corsConfig));
app.use(function (req, res, next) {
 console.log(`${req.method} ${req.url}`);
 next();
});
app.get('/', (req, res) => {
```

```
 const appStructure = {};
 if (fs.existsSync(extensionFolderPath)) {
 appStructure.extension = true;
 }
 if (fs.existsSync(widgetFolderPath)) {
 appStructure.widget = true;
 }
 res.json(appStructure);
});
app.get('/widget', (req, res) => {
 const widgetSrcPath = path.join(widgetFolderPath, 'index.html');
 const widgetManifestPath = path.join(widgetFolderPath, 'manifest.json');
 if (fs.existsSync(widgetFolderPath) && fs.existsSync(widgetSrcPath)) {
 const config = { path: 'widget/index.html' };
 if (fs.existsSync(widgetManifestPath)) {
 config.manifest = require(widgetManifestPath);
 }
 res.json(config);
 } else {
 res.status(404).end();
 }
});
app.get('/extension', (req, res) => {
 const extensionSrcPath = path.join(extensionFolderPath, 'index.js');
 const extensionManifestPath = path.join(
 extensionFolderPath,
 if (fs.existsSync(extensionFolderPath) && fs.existsSync(extensionSrcPath)) {
 const config = { path: 'extension/index.js' };
 if (fs.existsSync(extensionManifestPath)) {
 config.manifest = require(extensionManifestPath);
 }
 res.json(config);
 } else {
 res.status(404).end();
 }
});
```

```
app.use(express.static(path.join(__dirname, 'public'), { index: false }));
const server = require('http').createServer(app);
const port = config.port;
server.listen(port, () => {
 console.log(
 `WiNE application development server listening on port ${port}`,
});
```

#### 7.3.6 Step Two - Opening Chrome with Disabled Security

In order for VXT Mock Application to be able to fetch served Extension and Widget files, Chrome browser needs to be launched with disabled security.

Create a temporary folder for Chrome (for example "ChromeDev") and then run the following command:

#### • For Windows:

"C:\Program Files\Google\Chrome\Application\chrome.exe" --disable-web-security --disable-site-isolation-trials --allowrunning-insecure-content --user-data-dir="%LOCALAPPDATA%\ ChromeDev"

#### • For MacOS:

open -n -a "Google Chrome" --args --disable-web-security --disable-site-isolation-trials --allow-running-insecure-content --user-data-dir="/tmp/ChromeDev"

#### • For Linux:

google-chrome --disable-web-security --disable-site-isolationtrials --allow-running-insecure-content --user-data-dir="/tmp/ ChromeDev"

Once you've successfully opened Chrome with disabled security flags, proceed to VXT CMS (<https://samsungvx.com>).

#### <span id="page-99-0"></span>7.3.7 Step Three – Using VXT Mock App

#### • Enable Developer Mode:

- Open VXT Canvas.
- Press Ctrl+Shift+F or open developer tools and add the following key-value pair in application local storage ("devMode": true) and refresh page.
- In Dev Apps, you should see VXT App:

Figure 59 Find VXT Mock App.

![](_page_99_Picture_8.jpeg)

#### • Connect your code to VXT App:

- Enter VXT App and click "Your code".
- Provide base URL to your local server and click "Save".
- VXT Canvas will reload.
- Find VXT App again and click "Install":

Figure 60 Insert Your Code into VXT Mock App Shell.

![](_page_99_Figure_15.jpeg)

#### • Test your App on a screen:

- Your target App, hosted on provided address will be installed.
- Create content using your App and save it.
- Publish created content to your screen:

<span id="page-100-0"></span>Figure 61 Test Your Application on a Screen.

![](_page_100_Figure_7.jpeg)

7.3.8 Key Concepts for WiNE Development Server and VXT Mock App Usage

#### • File serving

• Endpoints should serve both the path to the main files (index. js for extension, index.html for widget) and their corresponding manifest files.

#### • Flexibility

• Server should work regardless of whether both extension and widget are present, or just extension.

#### • Compatibility

- Tizen/Android/Windows Players use HTTP.
- o Virtual Screen opened in Chrome launched with disabled security can use HTTP.
- o For using Virtual Screen opened in Chrome launched without disabled security, HTTPS might be necessary.

#### •Network

- Ensure both your server PC and the screen are in the same subnet.
- For testing on a physical device, make sure you provide the IP address of the server, not "localhost".

#### • Watermark

• A watermark will be applied to your Widget, both in VXT Canvas and VXT Player:

<span id="page-101-0"></span>Figure 62 "Samsung Demo" Watermark.

![](_page_101_Picture_5.jpeg)

## **7.4 Testing your Application directly in VXT Canvas**

In VXT Canvas, you can preview all PIRS features, making it a vital part of the testing process. In order to make Users want to purchase a license for your Application, you must pay close attention to how your Application (as a whole – not only the Widget) looks and functions in VXT Canvas, because this is where the journey starts.

Luckily, testing your Application in VXT Canvas is very easy and can be done both via uploading your App to VXT Developer Portal, as well as via WiNE Development Server and VXT Mock Application.

Advantages and Disadvantages of Using VXT Developer Portal for Testing Your

App in VXT Canvas.

Table 30

| Using VXT Developer Portal For Testing Your App In VXT Canvas                                                    |                                                                                                                                             |
|------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Advantages                                                                                                       | Disadvantages                                                                                                                               |
| No watermark added to the Widget.                                                                                | If bugs are found and code is updated, you must re-zip the archives<br>and edit the Application entry in VXT Developer Portal, which can be |
| Possibility to test, how other Components are displayed (cover logo,<br>icons, App name, App description, etc.). | time-consuming.                                                                                                                             |

#### Table 31

<span id="page-102-0"></span>Advantages and Disadvantages of Using WINE Development Server and VXT Mock App for Testing Your App in VXT Canvas.

| Using WINE Development Server and VXT Mock Application<br>for Testing Your App In VXT Canvas                                                                                                                                  |                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Advantages                                                                                                                                                                                                                    | Disadvantages                                                                                            |
| If bugs are found and code is updated, the changes can be easily<br>implemented and seen in VXT, without the need to zip and re-upload<br>the source code files (though a page refresh/server restart might<br>be necessary). | Watermark is added to the Widget.                                                                        |
|                                                                                                                                                                                                                               | You cannot test other Components (cover logo, icons, App name, App<br>description, etc.), just the code. |

Here are some key points to consider:

#### User Experience Testing:

- Ensure you test the user experience thoroughly. We advise you walk through the App with the mindset of an inexperienced User who sees your App for the very first time. Check if your entire PIRS App looks appealing – not only the Widget, but also Settings and Property Panel.
- Make sure your Extension reacts correctly to User's selections in Settings.
- Check responsiveness of your Widget and make sure it scales correctly to the size of canvas area.
- Check your backend communication with the VXT Widget to ensure seamless data flow and interaction.
- Make sure your Widget reacts correctly and seamlessly to User's selections in Property Panel.
- Check how your Application looks in Preview mode.

## **7.5 Testing your Application on a VXT Virtual Screen**

Before testing your Application on a real device, it is highly recommended to test it on a VXT Virtual Screen. This way, you can pre-determine how your Application behaves in VXT Player, leveraging the use of Developer Tools. Testing your Application on a Virtual Screen allows you to debug and resolve any issues before deploying the App to physical screens.

Table 32

<span id="page-103-0"></span>Advantages and Disadvantages of Using Virtual Screen for Testing Your App in VXT Player.

![](_page_103_Figure_4.jpeg)

#### 7.5.1 Steps for Testing

#### • Add a Virtual Screen to your VXT environment:

Figure 63

Add Screen.

![](_page_103_Picture_9.jpeg)

Figure 64

Open VXT Player in Your Browser.

![](_page_103_Figure_12.jpeg)

<span id="page-104-0"></span>Figure 65 Get Pairing Code.

![](_page_104_Picture_3.jpeg)

Figure 66 Insert Pairing Code and Pair Your Virtual Screen.

![](_page_104_Picture_5.jpeg)

#### • Deploy Your Application:

• If your App uses an embedded URL (for example, as an iframe), you can test in on a Screen by uploading it as a Web Content:

Figure 67 Enter Content Menu.

![](_page_104_Picture_9.jpeg)

<span id="page-105-0"></span>Figure 68 Figure 69 Add Content. Add Your Web Content (URL).

 Figure 70 Set the Web Content to Screen.

![](_page_105_Picture_4.jpeg)

NOTE: Using this method you can test only a part of your Application. To achieve more reliable results, testing your PIRS as a whole is necessary – it can be done by following the method described below.

• For comprehensive PIRS testing, use WiNE Development Server and VXT Mock Application:

[Follow the steps provided in "WiNE Development Server for PIRS Applications" Chapter.](#page-132-0)

#### • Access DevTools in Virtual Player:

• Open DevTools in your browser where Virtual Screen is running. This can be done by right-clicking on the virtual screen in your browser and selecting "Inspect" or by pressing Ctrl+Shift+I (Windows) or Cmd+Option+I (Mac):

<span id="page-106-0"></span>Figure 71 Virtual Screen and Developer Tools.

![](_page_106_Picture_7.jpeg)

#### • Test Application Functionality:

- Navigate through your application on the virtual screen as if you were using a physical device. Interact with all features, and ensure everything behaves as expected. This step is vital for verifying the functional aspects of your application.
- Debug issues using Developer Tools:
  - Elements Panel: Inspect and modify the DOM and CSS. This is useful for checking the structure and styling of your application.
  - Network Panel: Monitor network requests and responses. This is crucial for ensuring that your application is making and receiving the correct network calls.
  - Sources Panel: View and debug JavaScript. You can set breakpoints, step through code, and watch variables to understand the flow of your application.
  - Application Panel: Inspect storage, cookies, and other application-related data.

#### <span id="page-107-0"></span>• Optimize Performance:

- Use the Performance Panel to record and analyze your application's performance. This tool provides insights into how your application executes over time, highlighting areas that may cause slowdowns or inefficiencies.
- You can start a performance recording by clicking the "Record" button and then interacting with your application. Stop the recording to view a detailed breakdown of where time is being spent, such as in rendering, scripting, or network requests. This helps you identify performance bottlenecks.

#### • Confirm Resolution:

▪ After making changes based on your testing and debugging, retest your application to ensure all issues have been resolved. Verify that the application functions optimally under various conditions. This step involves thorough testing to confirm that your fixes and optimizations have been successful.

## **7.6 Testing your Application on your Physical Device**

After testing your Application on a Virtual Screen, it is now time to validate the results on real devices. Running your Application on a target device is the only way to determine how your Application will behave when it's live.

Ensuring the functionality of your VXT PIRS on a physical device is an indispensable phase of the development lifecycle due to the variations in web engine versions across different devices, which can significantly impact the behavior of your application. These discrepancies in web engine versions affect rendering, performance, and even feature availability, which can result in inconsistent user experiences across devices. Ensuring your application is compatible with these diverse environments is vital to deliver a seamless and reliable user experience.

#### 7.6.1 Steps for Testing

Table 33

Advantages and Disadvantages of Using Real Device for Testing Your App in VXT Player.

| Testing your Application on a real Device |                               |
|-------------------------------------------|-------------------------------|
| Advantages                                | Disadvantages                 |
| Reliable results.                         | No access to Developer Tools. |

#### • Add your Screen to VXT environment:

• Tizen 4.0 ~ 6.0

<span id="page-108-0"></span>![](_page_108_Figure_4.jpeg)

![](_page_109_Figure_2.jpeg)

![](_page_110_Picture_2.jpeg)

#### • Tizen 6.5+

<span id="page-111-0"></span>Tizen 6.5+ Preconditions Complete Initial Setup: • Make sure your device is connected to network • Accept T&C • Select VXT Player • Make sure your time settings are correct Table 35 Adding Tizen 6.5+ Screen to VXT.

![](_page_112_Figure_2.jpeg)

#### • Android Player

<span id="page-113-0"></span>Table 36 Adding Android Screen to VXT.

![](_page_113_Figure_4.jpeg)

![](_page_114_Figure_2.jpeg)

#### • Windows Player

<span id="page-115-0"></span>Table 37 Adding Windows Screen to VXT.

![](_page_115_Figure_4.jpeg)

![](_page_116_Figure_2.jpeg)

<span id="page-117-0"></span>![](_page_117_Figure_2.jpeg)

#### • Deploy Your Application:

• If your App uses an embedded URL (for example, as an iframe), you can test in on a Screen by uploading it as a Web Content:

Figure 72 Enter Content Menu.

![](_page_117_Picture_6.jpeg)

<span id="page-118-0"></span>Figure 73 Figure 74 Add Content. Add Your Web Content (URL).

Figure 75 Set the Web Content to Screen.

![](_page_118_Picture_4.jpeg)

NOTE: Using this method you can test only a part of your Application. To achieve more reliable results, testing your PIRS as a whole is necessary – it can be done by following the method described below.

• For comprehensive PIRS testing, use WiNE Development Server and VXT Mock Application:

NOTE: Make sure your development PC and the physical device are on the same subnet to allow seamless communication.

[Follow the steps provided in "WiNE Development Server for PIRS Applications" Chapter.](#page-94-0)

#### • Test Application Functionality:

- Interact with your application on the physical device, just as an end-user would. This includes navigating through menus, using interactive features, and performing tasks that your application supports.
- Pay attention to how the application renders and performs on the actual hardware.
- Record the screen to document issues. Use these recordings to analyze and identify any problems, as well as for future reference.

#### • Optimize Performance:

- Make necessary adjustments to improve rendering speed and responsiveness.
- Use screen recordings to compare results before and after tweaking Application's performance.

#### • Verify Consistency Across Devices:

- If you have access to multiple physical devices with different web engine versions, repeat the testing process on each device.
- Ensure your application behaves consistently across all target environments.

NOTE: When it comes to Samsung Screens, paying close attention to web engine version is crucial, as some modern JavaScript and CSS functionalities might not work on all the Screens, and therefore – the end result might be far from perfect. For more information, please study the table below:

<span id="page-120-0"></span>Table 38 Web Engine Versions.

| Tizen Version | Web engine Version |
|---------------|--------------------|
| Tizen 7.0     | Chromium M94       |
| Tizen 6.5     | Chromium M85       |
| Tizen 6.0     | Chromium M76       |
| Tizen 5.5     | Chromium M69       |
| Tizen 5.0     | Chromium M63       |
| Tizen 4.0     | Chromium M56       |

## **7.7 Best Practices**

Ensuring a high-quality user experience through meticulous testing is essential for developing reliable and efficient Applications. This Chapter provides an overview of the testing requirements necessary to align with Samsung's standards, ensuring compatibility and optimal performance across Samsung devices. Through comprehensive testing strategies and environments, developers can address potential issues early, resulting in a smoother and more satisfactory user experience. Moreover, submitting a well-tested PIRS Application is more likely to get through the SQA process smoothly.

Below you can find a list of best practices when it comes to PIRS development and testing:

#### • Process

- Understand that thorough testing on your end can significantly shorten and streamline the SQA process.
- Begin testing early in the development lifecycle.
- Maintain consistent testing throughout the development process.

- Continuously refine the application based on feedback.
- Keep detailed records of issues and their resolutions.

#### • Testing in VXT Canvas

- Pay attention to Settings and Property Panel elements' placing, ensuring a user-friendly and clean UI.
- Document use cases for each user scenario, covering all potential paths a User might take. This documentation helps in identifying and resolving issues quickly.
- Don't rely too much on the Preview in VXT Canvas it can give you a rough idea of how your App might look on a screen, but it will never be a substitute of testing your App on a real device.
- Leverage DevTools (both in VXT Canvas and in Virtual Screen) for debugging and optimization.
- In your Extension's code, apply settings, orientation and search query filtering, ensuring that only filtered content and categories are published.

#### • Testing on a Screen

- Test on actual hardware for comprehensive validation.
- Test on various devices with different web engine versions.
- Ensure uniform functionality across different devices.
- Optimize application for improved speed and responsiveness.
- In your Widget's code, implement correct handling of all playstates.

## <span id="page-122-0"></span>**8. Navigating SQA Phases for Seamless PIRS Inte gration with Samsung VXT CMS**

Proceeding through the SQA Process

## **8.1 Minimum Application Requirements to Qualify for SQA**

Development of a new PIRS is both a streamlined but also grand undertaking that requires multiple efforts from your Developers and Designers alike. On one side, WiNE API aims to simplify the process and get you developing with minimum delay. On the other hand, development for Samsung VXT CMS is intertwined with select hardships, and limitations as in all professional software engineering projects. Ultimately, the performance of your PIRS (both visual and actual) will be a direct result of these combined efforts.

Samsung strives to make End User satisfaction from using Samsung VXT a best-in-class experience that dwarfs that of any other Smart Signage Platform on the Market. As a result, it is key that all PIRS meet certain requirements for operability and performance prior to being accepted, and officially launched directly within Samsung VXT CMS.

The SQA Process explained further below is intended as a gateway to ensuring PIRS fulfill a level of quality that aids satisfying User expectations, both when using and configuring them within VXT Canvas, as well as later when deploying them to VXT Players (on multiple Screen types).

Before you submit your PIRS for processing through Samsung SQA, you need to be aware of what Samsung and its Testers will seek and scrutinize through various forms of testing. In doing so they will act to identify key parts and behavior of your PIRS, which may lessen an otherwise great End User experience.

Prior to submitting your PIRS to Samsung for SQA, you will need to ensure adequate testing has been performed on your side, and that the version you are submitting is mature in nature, and does not break the natural User flow in any meaningful way through its normal use. In particular, you should focus your efforts on validating all areas that the User is likely to encounter through general use, either in separate tests, or as a series of tests, whereby the next test relies on the result <span id="page-123-0"></span>of the one prior to it. This is especially true if your VXT App has multiple configuration options, and a User is more than likely to utilise them in combination with each other. Samsung recommends you emphasise your efforts on the following key areas of your PIRS:

- •How fast your App (Extension and Widget) loads in VXT Canvas
- Whether your Settings Pane, Property Panel is rendered correctly in VXT Canvas
- If your Widget is displayed correctly in Canvas, and zooms in/out responsively
- •How your Widget loads in VXT Player on multiple Screen Platforms
- •How your Widget displays across various Tizen versions
- Whether there are substantial delays when transitioning between Pages in a VXT Canvas Project containing multiple Widgets
- Ensuring a satisfactory UX/UI experience

The list above is not comprehensive, and merely aids to highlight key points where you should concentrate your attempts. Samsung understands that it is not possible to identify all potential pitfalls in your Application in the first batch of testing and evaluation. Samsung SQA Teams will also assist you in locating potential issues through the SQA Process, after which you will have the opportunity to rectify them by your Team. The more mature a version of your App prior to submitting it for Samsung SQA, the fewer issues will be communicated back to you.

## **8.2 The SQA Process explained**

The Samsung SQA Process is a series of phases designed to identify key issues in how your PIRS behaves both directly within VXT Canvas, as well as on VXT Player. Each Phase is individual, meaning it is fully isolated from each other. Altogether, there are three Phases, and each subsequent Phase aims to improve your App's performance to a greater degree. Ultimately, once all three are completed, the expected outcome is a version that qualifies for official release on Samsung VXT CMS.

All Samsung SQA Phases are performed by Samsung Testers within the same region where your Company is registered, thus where your App is submitted for qualification. In some cases, you may already be familiar with them through having exchanged prior communication. If this is your first PIRS SQA submission, you will discover their names in due course, for throughout the SQA Process you will be in constant communication with them as they identify issues in your App, and you provide feedback from your attempts to fix them. Samsung aims to make the SQA Process personal, meaning you will not be sending and receiving emails to/from generic mailboxes. If a select issue(s) are grand enough to require substantial clarification, a Samsung Tester or Engineer may elect to convey this information to you over a Conference Call. This is intended to assist you in overcoming major concerns and obstacles in your PIRS. In no circumstances should you feel left to face problems on your own.

Each Phase is designed to deliver key outcomes in accordance to its weighting within the SQA Process. Take a moment to study what each Phase involves, and what it strives to achieve.

#### • Phase 1

This marks the first time you have submitted your new PIRS for Samsung SQA. This version is expected to be mature, and after already having undergone a series of in-house tests by your Team. When submitting your PIRS for Phase 1, you will also need to supply a document listing your Test Cases and Results from your own testing. Samsung Testers will repeat these same Tests, and add additional ones designed to address areas that your Test Cases overlooked, or did not advance enough for their results to appear reliable.

Phase 1 will last circa Two Weeks, after which Samsung will email you a new list of Test Cases & Results along with feedback on outstanding issues. You may expect Samsung to identify a variety of issues from this Period. If your PIRS contains many Widgets and/ or configuration options (within Settings, or the Property Panel), the list of encountered issues is expected to extend beyond normal.

Once Samsung communicates this feedback back to you, your Team will also have a few weeks to go over them, and fix them based on description.

#### • Phase 2

At this point, your App has already been identified to contain a number of issues that needed addressing. It also commences once you are confident to have fixed them, and communicated this information back to the Samsung SQA representative.

Phase 2 will also last about Two Weeks, and Test Cases that proved cumbersome to overcome will once again be re-validated. Additional Test Cases will equally be added based on context. For example, Phase 1 may have concluded that your Widget(s) behave(s) abnormally on a specific Tizen version. In such case additional emphasis will be placed on such context. Once Phase 2 is completed, once again Samsung will communicate outstanding issues back to you for remedy by your Team.

Normally it is expected that your Team solves these issues in about Two Weeks, however Samsung understands that at this stage some bugs maybe harder to solve than others. In such case, this time period maybe extended to some degree to cater for additional development efforts. Additionally, for you to fully understand the root causes of select bugs, you may need further communication with Samsung Testers, either via email or over a Call. Feel free to reach out should this be the case.

#### • Phase 3

Good going! At this stage, your Development Team has learnt about a host of pressing issues concerning your App, and the chances are most of them have already been fixed. Thanks to efforts on both sides, your PIRS is truly shaping up!

Phase 3 is designed to iron out the worst of the worst issues, which have proven most difficult to solve. It is likely that several attempts at fixing them have already been attempted until this point, but have failed due to one or more reasons. Debugging will likely entail further communication efforts, and seeking in-depth understanding. Phase 3 is also expected to last Two Weeks, though may extend beyond this timeframe due to the nature of remaining issues.

During Phase 3 all problematic Test Cases will be once again be revalidated, and based on outcome further assistance will be provided to your Team by Samsung Engineers in order for them to be overcome. In select cases, the root cause of these severe bugs may lay within VXT Canvas and/or VXT Player. In such case, they will be escalated within Samsung for appropriate handling. In either instance, it is expected that all identified issues throughout the previous SQA Process Phases have been suitably addressed, and are no longer an ongoing concern.

## **8.3 Next Steps after SQA is Completed**

<span id="page-126-0"></span>Figure 76 SQA Process.

![](_page_126_Figure_5.jpeg)

<span id="page-127-0"></span>Congratulations! Your PIRS is now not only mature but also dedicated to delivering a quality orientated User experience, both within VXT Canvas as well a VXT Player.

Successfully completing the SQA Process is a formal qualifier to officially launching it on Samsung VXT CMS, where Users may choose to purchase it, and find its feature set beneficial to their business.

Once your PIRS has passed the SQA Process, and the results have been formally conveyed back to you, it is now only a matter of time when it becomes available to all who login to Samsung VXT CMS at <https://samsungvx.com>. The exact date when this happens is dependent on two things. Firstly, it is a case when the Samsung VXT Backend Team may integrate your App into Samsung VXT CMS. Secondly, it is down to finalising your Contract & Agreement with the Samsung VXT Business Team.

From the moment your PIRS is officially launched, it will be available for everyone from within the VXT Apps Menu option directly within VXT Canvas under the Category specified by you and/or Samsung. If you chose to limit it to a specific Region, it will only be available for Users logging in from such location(s).

Do not allow a single PIRS to determine your prosperous future with Samsung VXT CMS. If you have more ideas for applications in the pipeline, then share them with Samsung for mutual review. Samsung is always interested in superior ideas that satisfy User requirements across various Market Verticals. Do not hesitate to get in contact, as your Competitor(s) may follow suit before you do. If in doubt, contact your SQA Process Engineer for further guidance on how to proceed, and become a Prime B2B VXT Partner delivering many PIRS!

## <span id="page-128-0"></span>**9. Partnership in Business as a Successful Samsung VXT CMS Partner**

What happens once your VXT Application is Live on Samsung VXT CMS

## **9.1 Ownerships and Responsibilities**

Becoming a B2B VXT Partner and developing PIRS for Samsung VXT CMS can be a rewarding experience for your Company, especially as it allows you to scale to new Markets and Continents, and reap far encompassing benefits of having a vast and varied audience readily available. At the same time, it is also a period of mutual B2B participation in satisfying the needs and wants of this Market.

This section outlines such requirements and goals with the intent to increasing awareness among tasks that await before, during, and after you have successfully developed and launched your VXT App for availability on Samsung VXT CMS.

## **9.2 Maintaining & Updating Your PIRS**

From the moment your App is officially launched on Samsung VXT CMS, it becomes a hallmark of your Company and the talents of both your Developers, Designers, and Testers alike! We join in your satisfaction, and wish you a long deserved success.

Throughout the lifespan of your PIRS you remain its Owner and sole Developer. All successful software projects strive on the essential premise of continued operability. The same is true for PIRS, for they must deliver the same level of performance across VXT Platforms, and continue to do so over a period of years. A User choosing to use your PIRS must feel confident that it not only adheres to their expectations, but also ensures reliability in the months and years ahead.

Samsung is fully committed to maintaining the Samsung VXT CMS ecosystem to remain compliant with modern web development standards, and deliver a rich and rewarding End User experience. As a B2B VXT Partner, Samsung expects the same commitment by your Company in the following areas, not least limited to upholding the operability of your Apps itself:

• PIRS and all its Components (Source Code, JSON)

- <span id="page-129-0"></span>• Your B2B VXT Partner Backend (if used by your PIRS)
- 3rd Party API's (if used by your PIRS)
- VXT Templates (if used by your PIRS)

Should your existing PIRS version require ample changes to meet new Web Standards ensuring the same user experience, it will need to undergo renewed Testing in the form of commencing a new and full SQA Process. If other cases, if the latest version of your PIRS only incorporates minor changes (i.e. fixing JS bugs, CSS related glitches etc.), and providing this can be efficiently proven as solved through minimum testing, then it can be redeployed to Samsung VXT with minimum delay, and additional work.

In either case, you are required to implement regular reviews of your App to ensure it continues to deliver the same level of performance across different Screens running VXT Player. This is particular true in instances when VXT Player can be run on various Browsers and versions.

Samsung expects most PIRS will utilize a Backend as well as 3rd Party API's. In both these cases, you will need to ensure not only that your Backend is online, but also that it can satisfies ongoing service requirements and performance expectations instilled by Users of Samsung VXT CMS. If a User must wait too long for your App to fetch Content (as an example) from an external source, it may hinder their desire to proceed with its use over an extended time period. 3rd Party API's are also prone to evolve over time. Should this happen, compatibility in how your App interacts with them has to be maintained throughout their lifecycle. In cases when a 3rd Party API version becomes deprecated, you must closely monitor when such event is to unfold, and modify your App prior to this taking place.

## **9.3 Providing Technical Support for PIRS**

With Samsung VXT, Samsung introduces a new model for providing Technical Support for Users of your PIRS.

Should a User experience an issue with your PIRS, he/she will in the first instance contact Samsung Technical Support, who will investigate and act to ascertain the root cause of the problem experienced. If following analysis it is deemed to be related to Samsung VXT CMS by itself (including the VXT Backend), then it will be dealt with internally by any number of Samsung Technical Support and/or Development Teams and staff necessary to solve it. More so, these Teams of Samsung engineers will work as a collective force on a Global scale to both limit the impact these issues may have on Users of your App, but also strive to remedy these issues with minimum delay.

<span id="page-130-0"></span>Should analysis however suggest that the root cause lies within your App, then the User's support request will be forwarded to your Company for continued handling and remedy thereafter. For this reason, you will need to allocate adequate resources to act as Technical Support Engineers for supporting your PIRS, as well as take into account having staff on hand that speak the local language in which your Application is offered for purchase, as not all Users may prefer to communicate in English. This is particular true in select Countries and/or Regions where English proficiency is low.

Should Samsung Technical Support need to escalate a support request to you as a B2B VXT Partner, this information will be relayed to you in the form of a Support Ticket via a technical support ticketing Platform. This approach is designed to streamline communication between Samsung and B2B VXT Partners. Samsung recommends you communicate information on your current Ticketing System when you are preparing to launch your App. Such practice will, either assist in ensuring integration of your Ticketing System into that used by Samsung, or provide Samsung with the opportunity to work out a solution that is mutually compatible.

Providing Technical Support is a necessity, however you can strive to reduce the likelihood of a User needing to submit support requests via implementing a string of best practices:

Figure 77 Technical Support Schema.

![](_page_130_Figure_6.jpeg)

- Fixing all outstanding issues identified during internal testing
- Fixing all outstanding issues identified through Samsung SQA\*
- Making your App more user friendly
- Adding context information into your App

(\*) Pre-requisite to launching your PIRS on Samsung VXT CMS.

This can be achieved in a number of ways, but not least to using clear descriptions within the VXT Extension/Widget and/or labels in the VXT Property Panel, or providing animated storyboards or videos that may be displayed (activated by the User) showcasing steps to using your Application. A key aspect to remember is that if a User does not know how to successfully use your PIRS, and cannot seek assistance without submitting a support request, they are more likely to lose interest, and seek fulfillment with a PIRS from one of your competitors. Samsung recommends to always focus on making your App's UX best-in-class.

## <span id="page-132-0"></span>**10. WiNE API Reference**

Table 39 \$vxt Object Reference. \$vxt Description \$vxt object is added to the window instance by the WiNE API, allowing for communication with other components of PIRS. Methods createChannel(id: VXTId): Channel closeChannel(id: VXTId): void Description Description Extension/Widget calls this API to open communication channel with VXT Canvas/ VXT Player. Extension/Widget calls this API to close communication channel with VXT Canvas/ VXT Player. Parameters Parameters id: extension ID/ widget ID. \$vxtSubChannelId variable should be used to create channels of communication. id: extension ID/ widget ID. \$vxtSubChannelId variable should be used to create channels of communication. Example Example

let channel = \$vxt.createChannel(\$vxtSubChannelId); \$vxt.closeChannel(\$vxtSubChannelId);

### Table 40 Channel Reference. Channel Description Communication channel is required for Extension/Widget to communicate with the VXT Canvas/Player and publish/subscribe events in the WiNE framework. Methods subscribe(event: string, callback: (data: Object) => void): void publish(event: string, payload: Object): void

<span id="page-133-0"></span>

| Channel                                                                                                                                                                            |                                                                                                                                                                                                                                                                                               |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description                                                                                                                                                                        | Description                                                                                                                                                                                                                                                                                   |
| Subscribe method enables extension/widget to receive events from the WINE framework and to modify application's behaviour based on data received.                                  | Publish method enables widget/extension to send events to the WINE framework and impact the VXT UI.                                                                                                                                                                                           |
| Parameters                                                                                                                                                                         | Parameters                                                                                                                                                                                                                                                                                    |
| Event: String that describes the kind of event subscribed by the Extension/Widget                                                                                                  | Event: String that describes the type of event send by the Extension/Widget                                                                                                                                                                                                                   |
| Callback: Handler function called upon receiving event from the WINE API. This function handles information obtained in the event. Received information varies based on the Event. | Response: Object containing additional data that are send by the Extension/Widget. Object should contain two keys:<br>type: String – specifies Event Type<br>payload: Object – actual data that are being sent while publishing an Event. Structure of this object varies depending on Event. |
| Example                                                                                                                                                                            | Example                                                                                                                                                                                                                                                                                       |
| channel.subscribe(" <event> ", ( <response> ) => { //do<br>something });                                                                                                           | channel.publish(" <event> ", { <response> });                                                                                                                                                                                                                                                 |

Table 41 Subscribe Events Reference.

| Subscribe Events                                                                                                                                                                                                                                                                                                                                                                             |                                                                                                                                                                                                                              |                                                                                                                                                                                     |                                       |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| "get"                                                                                                                                                                                                                                                                                                                                                                                        | "config"                                                                                                                                                                                                                     | "playstate"                                                                                                                                                                         | "vxtstate"                            |
| Description                                                                                                                                                                                                                                                                                                                                                                                  | Description                                                                                                                                                                                                                  | Description                                                                                                                                                                         | Description                           |
| This Event fires when User clicks "Save" in<br>Settings, or (if an Application doesn't use<br>them), when the App is launched. Later on, it<br>fires on orientation change or search query<br>input.<br>It can be thought of as an initial Event.<br>This Event should be followed by publishing<br>"data" Event to display either list of Widgets<br>("contents") or metadata ("metadata"). | Information about configuration<br>properties' states (state of Property Panel<br>and the hidden property), and Widget's<br>instance ID.<br>Upon receiving this Event, Widget needs<br>to update based on the received data. | Information about the state of<br>playing the Widget (both in VXT<br>Canvas and VXT Player).<br>Upon receiving this Event, Widget<br>needs to update based on the<br>received data. | Information about VXT Canvas Project. |
| App Component                                                                                                                                                                                                                                                                                                                                                                                | App Component                                                                                                                                                                                                                | App Component                                                                                                                                                                       | App Component                         |
| Extension                                                                                                                                                                                                                                                                                                                                                                                    | Widget                                                                                                                                                                                                                       | Widget                                                                                                                                                                              | Widget                                |
| Data Structure                                                                                                                                                                                                                                                                                                                                                                               | Data Structure                                                                                                                                                                                                               | Data Structure                                                                                                                                                                      | Data Structure                        |

#### Subscribe Events

```
For type: "content":
    "type": "content",
    "payload": {
    "searchQuery": query: Str,
    "language": language: Str,
    "orientation":
   orientation: Str,
    "id": workspaceId: VXTWork-
   spaceStr,
    settingsKey: Str settingsVal-
   ue: any
    }
For type: "metadata":
    "type": "metadata",
    "payload": { 
    "language": language: Str,
    settingsKey: Str settingsVal-
   ue: any
                                                "data": {
                                               getString
                                               {
                                                "data": {
                                                }],
                                                },
```

 } }

```
// IN VXT CANVAS
 propPanelTabName: Str : {
 propPanelKey: Str : propPan-
elValue: any,
 "subscription": {},
 "theme": {},
 "vxtId": workspaceId: VXTWork-
spaceString,
 "widgetId": widgetId: VXTWid-
// IN VXT PLAYER
 propPanelTabName: Str: [{
 propPanelKey: Str : propPan-
elValue: any,
 "subscription": {},
 "theme": {},
 "vxtId": workspaceId: VXTWork-
spaceString,
 "widgetId": widgetId: VXTWid-
getString,
 "playerData": {
 "tags": [{
 "key": tagKey: Str,
 "name": tagName: Str,
 "value": tagValue: Str
 }]: Array <{key: Str, name: Str, 
value: Str}>,
 "name": screenName: Str,
 "orientation": orientation: Str,
 "absolute": {
 "x": xValue: Number,
 "y": yValue: Number,
 "width": widthValue: Number,
 "height": heightValue: 
Number,
 }
 }
```

```
 "type": playstateType: Str,
 "payload": {}
                                               "type": vxtstateType: Str,
                                               "payload": {}
```

| Subscribe Events                                                                               |               |                                                                                                                                                                                                                                                                                     |                                                                                        |
|------------------------------------------------------------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| Types                                                                                          | Types         | Types (playstateType)                                                                                                                                                                                                                                                               | Types (playstateType)                                                                  |
| "content" - in Content Driven<br>Applications; fires when Extension<br>should publish content. | Type not used | "ready" - fires when Widget is loaded;<br>upon receiving this playstate message<br>the Widget prepares content to be<br>played in next lifecycle Event.                                                                                                                             | "new" - fires when User clicks "New" in<br>VXT Canvas.                                 |
| "metadata" - in Data Driven<br>Applications; fires when Extension<br>should publish metadata.  |               | "play" - fires when Widget is loaded and<br>played; upon receiving this playstate<br>message the Widget starts displaying<br>its content.                                                                                                                                           | "save" - fires when User clicks "Save" or<br>"Save as" in VXT Canvas.                  |
|                                                                                                |               | "hold" - fires when VXT Player exit<br>confirmation pop-up is displayed; upon<br>receiving this playstate message the<br>widget pauses displaying the content<br>and renders the default UI of the widget                                                                           | "preview" - This type of vxtstate fires<br>when User clicks "Preview" in VXT<br>Canvas |
|                                                                                                |               | "resume" - fires when user clicks "cancel"<br>in the aforementioned confirmation<br>popup; upon receiving this playstate<br>message the widget resumes displaying<br>the content and hides the default UI.                                                                          |                                                                                        |
|                                                                                                |               | "stop" - fires when User discards<br>project / deletes Widget / the playing is<br>stopped - upon receiving this playstate<br>message the Widget should finish<br>playing content, close communication,<br>disconnect from external sources, stop<br>timers and close platform APIs. |                                                                                        |

<span id="page-136-0"></span>Table 42 Publish Events Reference.

| "data"                                                                                                                                                                                                                                      |                                                                                                                                                                                                              | "toastMessage"                                                                          |  |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|--|
|                                                                                                                                                                                                                                             | Description                                                                                                                                                                                                  | Description                                                                             |  |
| Extension should fire this event in response to "get" operation<br>returning data with list of Widgets for type "contents" or guidelines<br>for User for type "metadata".<br>Widget should fire this event in order to update its Manifest. |                                                                                                                                                                                                              | Widget fires this event in order to display a pop-up toast message in<br>VXT Canvas UI. |  |
| App Component                                                                                                                                                                                                                               | App Component                                                                                                                                                                                                | App Component                                                                           |  |
| Extension                                                                                                                                                                                                                                   | Widget                                                                                                                                                                                                       | Widget                                                                                  |  |
| Types                                                                                                                                                                                                                                       | Types                                                                                                                                                                                                        | Types (toastType)                                                                       |  |
| "contents" – publish list of<br>Widgets                                                                                                                                                                                                     | "widgetManifest" – update<br>Property Panel                                                                                                                                                                  | "info" – display green pop-up with info icon                                            |  |
| "metadata" – publish<br>guidelines                                                                                                                                                                                                          |                                                                                                                                                                                                              | "warning" – display red pop-up with warning icon                                        |  |
|                                                                                                                                                                                                                                             |                                                                                                                                                                                                              | "error" – display red pop-up with error icon                                            |  |
|                                                                                                                                                                                                                                             |                                                                                                                                                                                                              | "success" – display blue pop-up with success icon                                       |  |
| Data Structure                                                                                                                                                                                                                              | Data Structure                                                                                                                                                                                               | Data Structure                                                                          |  |
| For type: "contents":<br>{<br>"type": "contents",<br>"payload": {<br>"categories": [<br>Category<br>…<br>]: Array <String   {name:<br>Str, displayMode: Str}>,<br>"content": [<br>Content<br>]: Array <Object><br>}<br>}                    | {<br>"type": "widgetMan-<br>ifest",<br>"payload": {<br>propPanelTabName:<br>Str: [<br>{<br>"id": propPanelKey:<br>Str,<br>propToUpdate: Str :<br>updatedValue: any<br>},<br>…<br>]: Array <Object><br>}<br>} | {<br>"type": toastType : Str,<br>"payload": {<br>"message": Str<br>}<br>}               |  |
| For type: "metadata":<br>{<br>"type": "metadata",<br>"payload": [<br>metadataObject:<br>Object,<br>…<br>]: Array <Object><br>}                                                                                                              |                                                                                                                                                                                                              |                                                                                         |  |

<span id="page-137-0"></span>Table 43

#### Content Object Reference.

#### Content Object

```
interface Content {
 "resourceType": resourceType: String,
 "resourceId": resourceId: String,
 "resourceName": resourceName: String,
 "resourceSize": resourceSize: String,
 "thumbnailPath": thumbnailPath: String,
 "isLandscape": isLandscape: Boolean,
 "category": categoryName: String,
 "orientation": orientation: String,
 "keywords": keywords: String,
 "viewEdit?": viewEdit: Object,
 "config?": configObject: Object,
 "children?": contentArr: Array,
}
```

```
enum ResourceType {
 FOLDER = 'FOLDER'
enum Orientation {
 LANDSCAPE = 'landscape',
 PORTRAIT = 'portrait'
}
```

#### Table 44

Category Reference.

#### Category

```
 interface Category {
 name: string;
 displayMode: CategoryDisplayMode;
```

enum CategoryDisplayMode { GRID = 'grid',

NOTE: These interfaces and enums have been re-named solely for the purpose of this Guide.

Table 45

Configuration Properties Reference.

| Configuration Properties |                     |                                                                                                                                                                        |                                                                       |
|--------------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Type                     | Other<br>Properties | Property Description                                                                                                                                                   | Supported Values                                                      |
| text                     | id                  | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                      | Number, String<br>Length: 1~100 characters                            |
|                          | caption             | Title to display above the element.                                                                                                                                    | Number,<br>String,<br>Special characters<br>Length: 1~100 characters  |
|                          | value               | Custom default value overwritten later<br>by User's input.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | Number,<br>String,<br>Special characters<br>Length: 0~1000 characters |

|        |                               | Configuration Properties                                                                                                                                               |                                                                                        |
|--------|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| text   | Multiline<br>(optional)       | When this property is present and set to<br>true, input box will turn into a text area.                                                                                | Boolean<br>Default: false                                                              |
|        | charactersLimit<br>(optional) | Displays how many characters can be<br>used as input value.<br>Works only with "multiline" property<br>set to true.                                                    | Number                                                                                 |
|        | label<br>(optional)           | A placeholder.                                                                                                                                                         | String                                                                                 |
|        | viewState<br>(optional)       | Determines if element should be active,<br>disabled or hidden.                                                                                                         | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |
|        | size<br>(optional)            | Sets custom size of element.                                                                                                                                           | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|        | position<br>(optional)        | Sets custom position of element.                                                                                                                                       | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| number | id                            | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                      | Number, String<br>Length: 1~100 characters                                             |
|        | caption                       | Title to display on the left side of the<br>element.                                                                                                                   | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                   |
|        | value                         | Custom default value overwritten later<br>by User's input.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | Number                                                                                 |
|        | min                           | The minimum value permitted for entry.                                                                                                                                 | Number                                                                                 |

|        |                           | Configuration Properties                                                                                                                                                       |                                                                                          |
|--------|---------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| number | max                       | The maximum value permitted for entry.                                                                                                                                         | Number                                                                                   |
|        | numericType<br>(optional) | The numeric data sub-type that is<br>permitted for entry.                                                                                                                      | String<br>Possible values:<br>decimal/float<br>Default: float                            |
|        | units<br>(optional)       | The unit of the entered value displayed<br>on the right side of the element.                                                                                                   | String                                                                                   |
|        | label<br>(optional)       | A placeholder.                                                                                                                                                                 | String                                                                                   |
|        | viewState<br>(optional)   | Determines if element should be active,<br>disabled or hidden.                                                                                                                 | String<br>Possible values:<br>show/hide/disable<br>Default: show                         |
|        | size<br>(optional)        | Sets custom size of element.                                                                                                                                                   | String<br>Possible values:<br>small/medium/large<br>Default: medium                      |
|        | position<br>(optional)    | Sets custom position of element.                                                                                                                                               | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values.   |
| date   | id                        | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                              | Number, String<br>Length: 1~100 characters                                               |
|        | caption                   | Title to display above the element.                                                                                                                                            | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                     |
|        | value                     | Custom default value overwritten later<br>by User's selection.<br><br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | String<br>the value must match the format:<br>YYYY-MM-DD /<br>MM-DD-YYYY /<br>DD-MM-YYYY |

|      |                         | Configuration Properties                                                                                                                                                   |                                                                                              |
|------|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| date | format                  | Date format.                                                                                                                                                               | String<br>Possible values:<br>YYYY-MM-DD / MM-DD-YYYY /<br>DD-MM-YYYY<br>Default: YYYY-MM-DD |
|      | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                                                                             | String<br>Possible values:<br>show/hide/disable<br>Default: show                             |
|      | size<br>(optional)      | Sets custom size of element.                                                                                                                                               | String<br>Possible values:<br>small/medium/large<br>Default: medium                          |
|      | position<br>(optional)  | Sets custom position of element.                                                                                                                                           | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values.       |
| time | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                          | Number, String<br>Length: 1~100 characters                                                   |
|      | caption                 | Title to display above the element.                                                                                                                                        | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                         |
|      | value                   | Custom default value overwritten later<br>by User's selection.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | String<br>The value must match the format:<br>HH:MM                                          |
|      | format                  | Time format.                                                                                                                                                               | String<br>Possible values:<br>HH:MM / 12h(HH:MM)                                             |

| Configuration Properties |                          |                                                                                                                                                                                                                                                             |                                                                                        |
|--------------------------|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| time                     | viewState<br>(optional)  | Determines if element should be active,<br>disabled or hidden.                                                                                                                                                                                              | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |
|                          | size<br>(optional)       | Sets custom size of element.                                                                                                                                                                                                                                | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|                          | position<br>(optional)   | Sets custom position of element.                                                                                                                                                                                                                            | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| color                    | id                       | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                                                                                                           | Number, String<br>Length: 1~100 characters                                             |
|                          | caption                  | Title to display above the element.                                                                                                                                                                                                                         | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                   |
|                          | value                    | Custom default value overwritten later<br>by User's selection.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file.                                                                                  | String<br>Must be a valid color format                                                 |
|                          | parameters<br>(optional) | Array of elements of type "range" to<br>display extra custom color sub-options.<br>NOTE: None of these sub-options are<br>applied automatically – this element<br>works just like any other of type:<br>"range" – it will simply inform us of<br>its value. | An array of configuration objects of<br>type: "range".                                 |
|                          | viewState<br>(optional)  | Determines if element should be active,<br>disabled or hidden.                                                                                                                                                                                              | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |

| color | size<br>(optional)      | Sets custom size of element.                                                                                                                                                                         | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|-------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
|       | position<br>(optional)  | Sets custom position of element.                                                                                                                                                                     | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| media | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                                                    | Number, String<br>Length: 1~100 characters                                             |
|       | mode                    | Determines, if User can select multiple<br>media items, or just one at a time.                                                                                                                       | String<br>Possible values:<br>single/multi                                             |
|       | mediaType               | Type of media possible for selection.                                                                                                                                                                | String<br>Possible values:<br>image                                                    |
|       | caption                 | Title to display above the element.                                                                                                                                                                  | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                   |
|       | value                   | Custom default value (a path to<br>media file) overwritten later by User's<br>selection.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | String<br>Path to media file.                                                          |
|       | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                                                                                                       | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |

| media    | size<br>(optional)      | Sets custom size of element.                                                                                                                                                   | String<br>Possible values:<br>small/medium/large<br>Default: medium                                                                                                                                                                                                                      |
|----------|-------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|          | position<br>(optional)  | Sets custom position of element.                                                                                                                                               | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric values.                                                                                                                                                                                                      |
| dropdown | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                              | Number, String<br>Length: 1~100 characters                                                                                                                                                                                                                                               |
|          | caption                 | Title to display on mouse hover over the<br>dropdown element.                                                                                                                  | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                                                                                                                                                                                                                     |
|          | list                    | Array of selectable values.                                                                                                                                                    | Array of strings/objects with the<br>following properties, that support<br>strings (Text and icon) and booleans<br>(displayText):<br>Text – name of list item<br>Icon – icon to display next to the item<br>displayText – if list item name should<br>be displayed<br>Max list length: 5 |
|          | value                   | Custom default value overwritten later<br>by User's selection.<br><br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | String/object with the following<br>properties, that support strings (Text<br>and icon) and booleans (displayText):<br>Text – name of list item<br>Icon – icon to display next to the item<br>displayText – if list item name should<br>be displayed                                     |
|          | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                                                                                 | String<br>Possible values:<br>show/hide/disable<br>Default: show                                                                                                                                                                                                                         |

| Configuration Properties |                         |                                                                                                                                                                            |                                                                                        |
|--------------------------|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| dropdown                 | size<br>(optional)      | Sets custom size of element.                                                                                                                                               | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|                          | position<br>(optional)  | Sets custom position of element.                                                                                                                                           | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| range                    | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                          | Number, String<br>Length: 1~100 characters                                             |
|                          | caption                 | Title to display above the element.                                                                                                                                        | Number, String, Special characters<br>Length: 1~100 characters                         |
|                          | min                     | The minimum value permitted for entry.                                                                                                                                     | Number                                                                                 |
|                          | max                     | The maximum value permitted for entry.                                                                                                                                     | Number                                                                                 |
|                          | step                    | A unit of movement.                                                                                                                                                        | Number                                                                                 |
|                          | value                   | Custom default value overwritten later<br>by User's selection.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file. | Number                                                                                 |
|                          | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                                                                             | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |
|                          | size<br>(optional)      | Sets custom size of element.                                                                                                                                               | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |

| Configuration Properties |                         |                                                                                                                                                                   |                                                                                     |
|--------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| range                    | position<br>(optional)  | Sets custom position of element.                                                                                                                                  | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric values. |
| checkbox                 | id                      | Unique ID that will be returned as a response of a "config" event that we subscribe to in Widget's JS file.                                                       | Number, String<br>Length: 1~100 characters                                          |
|                          | caption                 | Title to display on the right side of the element.                                                                                                                | Number, String, Special characters<br>Length: 1~100 characters                      |
|                          | value                   | Custom default value overwritten later by User's selection.<br>Value will be returned as a response of a "config" event that we subscribe to in Widget's JS file. | Boolean                                                                             |
|                          | viewState<br>(optional) | Determines if element should be active, disabled or hidden.                                                                                                       | String<br>Possible values:<br>show/hide/disable<br>Default: show                    |
|                          | size<br>(optional)      | Sets custom size of element.                                                                                                                                      | String<br>Possible values:<br>small/medium/large<br>Default: medium                 |
|                          | position<br>(optional)  | Sets custom position of element.                                                                                                                                  | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric values. |
| toggle                   | id                      | Unique ID that will be returned as a response of a "config" event that we subscribe to in Widget's JS file.                                                       | Number, String<br>Length: 1~100 characters                                          |

| Configuration Properties |                         |                                                                                                                                                                                                      |                                                                                        |
|--------------------------|-------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| toggle                   | caption                 | Title to display next to the element.                                                                                                                                                                | Number,<br>String,<br>Special characters<br>Length: 1~100 characters                   |
|                          | value                   | Custom default value overwritten later<br>by User's selection.<br>Value will be returned as a response of<br>a "config" event that we subscribe to in<br>Widget's JS file.                           | Boolean                                                                                |
|                          | rightside<br>(optional) | Toggle is by default sticked to the<br>left side of parent container. With the<br>"rightside" property present and set to<br>true, we can stick the toggle to the right<br>side of parent container. | Boolean                                                                                |
|                          | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                                                                                                       | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |
|                          | size<br>(optional)      | Sets custom size of element.                                                                                                                                                                         | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|                          | position<br>(optional)  | Sets custom position of element.                                                                                                                                                                     | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| radio                    | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                                                    | Number, String<br>Length: 1~100 characters                                             |
|                          | caption                 | Title to display above the element.                                                                                                                                                                  | Number, String, Special characters<br>Length: 1~100 characters                         |
|                          | list                    | Array of selectable values.                                                                                                                                                                          | String array<br>Max list length: 5                                                     |

|       |                         | Configuration Properties                                                                                                                                                    |                                                                                            |
|-------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| radio | value                   | Custom default value overwritten later<br>by User's selection.<br><br>Value will be returned as a response of a "config" event that we subscribe to in<br>Widget's JS file. | String                                                                                     |
|       | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                                                                              | String<br><br>Possible values:<br>show/hide/disable<br><br>Default: show                   |
|       | size<br>(optional)      | Sets custom size of element.                                                                                                                                                | String<br><br>Possible values:<br>small/medium/large<br><br>Default: medium                |
|       | position<br>(optional)  | Sets custom position of element.                                                                                                                                            | Object with two properties: "x" and "y"<br><br>Both "x" and "y" support numeric<br>values. |
| url   | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                           | Number, String<br><br>Length: 1~100 characters                                             |
|       | caption                 | Title to display over (on) the clickable<br>button                                                                                                                          | Number, String, Special characters<br><br>Length: 1~100 characters                         |
|       | value                   | Target url to be opened either inside a<br>pop-up window or in a new tab.                                                                                                   | string<br><br>0-1000 characters<br><br>URL                                                 |
|       | openType                | Determines, whether the URL should<br>be displayed inside a pop-up modal<br>(dialog), or in a new tab (window).                                                             | String<br><br>Possible values: dialog/window                                               |

|     |                                    | Configuration Properties                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |                                                                                                                                                        |
|-----|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| url | dialogPosition                     | Define, where the dialog modal should<br>be positioned.<br>Works only with "openType" property set<br>to "dialog".                                                                                                                                                                                                                                                                                                                                                                                                           | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values.<br>Default:<br>{ "x": 0, "y": 0 }                               |
|     | dialogSize                         | Set custom size of dialog modal.<br>Works only with "openType" property set<br>to "dialog".                                                                                                                                                                                                                                                                                                                                                                                                                                  | Object with two properties: width<br>and height<br>Both "width" and "height" support<br>numeric values.<br>Default:<br>{ "width": 400, "height": 500 } |
|     | dialogAuthValidation<br>(optional) | Backend API to get authentication<br>token.<br><br>If this property is provided, VXT Canvas<br>will send validation request after dialog<br>is closed.<br><br>Auth validation response payload<br>should be in JSON format, which will be<br>validated by VXT Canvas. If the format<br>is correct, the response will be returned<br>as a value of the "value" property. It is<br>then Widget's responsibility to handle<br>positive/negative auth validation.<br><br>Works only with "openType" property set<br>to "dialog". | String<br><br>API                                                                                                                                      |
|     | viewState<br>(optional)            | Determines if element should be active,<br>disabled or hidden.                                                                                                                                                                                                                                                                                                                                                                                                                                                               | String<br><br>Possible values:<br>show/hide/disable<br><br>Default: show                                                                               |
|     | size<br>(optional)                 | Sets custom size of element (button).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | String<br><br>Possible values:<br>small/medium/large<br><br>Default: medium                                                                            |

|                                                    |                          | Configuration Properties                                                                                                                                                                                                                                                                                                              |                                                                                        |
|----------------------------------------------------|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| url                                                | position<br>(optional)   | Sets custom position of element<br>(button).                                                                                                                                                                                                                                                                                          | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| img<br>NOTE: Type<br>not supported<br>in Settings. | id                       | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                                                                                                                                                                                                     | Number, String<br>Length: 1~100 characters                                             |
|                                                    | caption                  | Title to display above the element.                                                                                                                                                                                                                                                                                                   | Number, String, Special characters<br>Length: 1~100 characters                         |
|                                                    | value                    | A path to image file.                                                                                                                                                                                                                                                                                                                 | String<br>Path to image file.                                                          |
|                                                    | parameters<br>(optional) | An option to display an extra side panel<br>attached to the left side of the Property<br>Panel.<br>We can display various configuration<br>elements inside Parameters side<br>panel, except for "gridImage" – if we<br>want to display images in a grid inside<br>Parameters panel, we should use the<br>"children" property instead. | Array of any configuration objects,<br>except for "gridImage".                         |
|                                                    | children<br>(optional)   | Grid of images, which should be<br>displayed inside Parameters side panel.<br>It's actually a property of "parameters"<br>property.                                                                                                                                                                                                   | Array of configuration objects of type:<br>"img".                                      |
|                                                    | ratio<br>(optional)      | Ratio of displayed image button.                                                                                                                                                                                                                                                                                                      | String<br>Possible values:<br>16:9/9:16/1:1<br>Default: 16:9                           |
|                                                    | viewSate<br>(optional)   | Determines if element should be active,<br>disabled or hidden.                                                                                                                                                                                                                                                                        | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |

|                                                             |                         | Configuration Properties                                                                                          |                                                                                        |
|-------------------------------------------------------------|-------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| img<br>NOTE: Type<br>not supported<br>in Settings.          | size<br>(optional)      | Sets custom size of element.                                                                                      | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|                                                             | position<br>(optional)  | Sets custom position of element.                                                                                  | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| gridImage<br>NOTE:<br>Type not<br>supported in<br>Settings. | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file. | Number, String<br>Length: 1~100 characters                                             |
|                                                             | list                    | Array of image elements of to display<br>in a grid.                                                               | Array of configuration objects of type:<br>"img".                                      |
|                                                             | value                   | Path to image file, selected from a grid.                                                                         | String<br>Path to image file.                                                          |
|                                                             | caption<br>(optional)   | Title to display above the element.                                                                               | Number, String, Special characters<br>Length: 1~100 characters                         |
|                                                             | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                    | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |
|                                                             | size<br>(optional)      | Sets custom size of element.                                                                                      | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|                                                             | position<br>(optional)  | Sets custom position of element.                                                                                  | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |

|           |                        | Configuration Properties                                                                                                                                   |                                                                                        |
|-----------|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| gridRange | id                     | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                          | Number, String<br>Length: 1~100 characters                                             |
|           | caption                | Title to display above the element.                                                                                                                        | Number, String, Special characters<br>Length: 1~100 characters                         |
|           | link                   | A checkbox, which enables linking all<br>the sliders together. If the sliders are<br>linked, when any of them gets updated,<br>it affects all of the rest. | Boolean<br>Default: true                                                               |
|           | list                   | Array of slider elements of to display<br>in a grid.                                                                                                       | Array of configuration objects of type:<br>"range".                                    |
|           | size<br>(optional)     | Sets custom size of element.                                                                                                                               | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|           | position<br>(optional) | Sets custom position of element.                                                                                                                           | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| accordion | id                     | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file.                                          | Number, String<br>Length: 1~100 characters                                             |
|           | caption                | Title to display above the element (next<br>to the fold/unfold button).                                                                                    | Number, String, Special characters<br>Length: 1~100 characters                         |
|           | list                   | Array of configuration elements to be<br>displayed in accordion.                                                                                           | Array of configuration objects                                                         |
|           | size<br>(optional)     | Sets custom size of element.                                                                                                                               | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |

|         |                         | Configuration Properties                                       |                                                                                        |
|---------|-------------------------|----------------------------------------------------------------|----------------------------------------------------------------------------------------|
| message | id                      | Unique ID.                                                     | Number, String<br>Length: 1~100 characters                                             |
|         | value                   | Body of a message.                                             | String                                                                                 |
|         | caption<br>(optional)   | Title to display above the message body.                       | Number, String, Special characters<br>Length: 1~100 characters                         |
|         | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden. | String<br>Possible values:<br>show/hide/disable<br>Default: show                       |
|         | size<br>(optional)      | Sets custom size of element.                                   | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|         | position<br>(optional)  | Sets custom position of element.                               | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| guide   | id                      | Unique ID.                                                     | Number, String<br>Length: 1~100 characters                                             |
|         | value                   | Text to display on mouse hover over the<br>tooltip.            | String<br>String<br>Possible values:<br>show/hide/disable<br>Default: show             |

| guide   | viewState<br>(optional) | Determines if element should be active,<br>disabled or hidden.                                                    | String<br>String<br>Possible values:<br>show/hide/disable<br>Default: show             |
|---------|-------------------------|-------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
|         | size<br>(optional)      | Sets custom size of element.                                                                                      | String<br>Possible values:<br>small/medium/large<br>Default: medium                    |
|         | position<br>(optional)  | Sets custom position of element.                                                                                  | Object with two properties: "x" and "y"<br>Both "x" and "y" support numeric<br>values. |
| divider | id                      | Unique ID.                                                                                                        | Number, String<br>Length: 1~100 characters                                             |
| hidden  | id                      | Unique ID that will be returned as a<br>response of a "config" event that we<br>subscribe to in Widget's JS file. | Number, String<br>Length: 1~100 characters                                             |
|         | value                   | Any value that should be passed to the<br>Widget.                                                                 | Number, String                                                                         |

<span id="page-154-0"></span>Table 46 Configuration Objects Examples.

![](_page_154_Figure_3.jpeg)

![](_page_155_Figure_2.jpeg)

![](_page_156_Figure_2.jpeg)

![](_page_157_Figure_2.jpeg)

![](_page_158_Figure_2.jpeg)

![](_page_159_Figure_2.jpeg)

![](_page_160_Figure_2.jpeg)

![](_page_161_Figure_2.jpeg)

<span id="page-162-0"></span>Table 47 Metadata Properties Reference.

| Type      | Other Properties          | Descriptions                                                                                                                                                                                                                                                      |
|-----------|---------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| header    | title                     | String to be displayed as a header.                                                                                                                                                                                                                               |
| paragraph | title                     | String to be displayed as paragraph title.                                                                                                                                                                                                                        |
|           | description               | Body of the paragraph.                                                                                                                                                                                                                                            |
|           | image<br>(optional)       | Path to image to be displayed between paragraph title and paragraph body.                                                                                                                                                                                         |
| carousel  | items                     | Array of metadata elements of type "header" and/or "paragraph" to be displayed in carousel format.                                                                                                                                                                |
| signin    | title                     | String to be displayed above the service providers set.                                                                                                                                                                                                           |
|           | services<br>(optional)    | Array of service names to be displayed next to the sign in/sign out buttons.<br>If this property is not specified, VXT Canvas will send a request to the auth/<br>endpoint with value set to "ALL", and the service list will be generated based on the response. |
|           | displayType<br>(optional) | String which defines, how service providers should be displayed.<br>Possible values:<br>grid/dropdown                                                                                                                                                             |
| divider   | -                         | Display a horizontal line.                                                                                                                                                                                                                                        |

<span id="page-163-0"></span>Table 48 Metadata Objects Examples.

![](_page_163_Figure_3.jpeg)

![](_page_164_Figure_2.jpeg)

<span id="page-165-0"></span>Table 49 WiNE Data Endpoints Glossary Reference.

| Term            | Description                                                                                             |
|-----------------|---------------------------------------------------------------------------------------------------------|
| VXT User        | A User of VXT CMS.                                                                                      |
| POS             | Point Of Sale.                                                                                          |
| POS Owner       | A person who owns and runs POS hardware terminal for their business (for example, restaurant<br>owner). |
| POS Credentials | ID/secret for signing in to POS.                                                                        |
| POS Data        | Menu data, which POS stores in its database.                                                            |
| Data Provider   | Who gathers/manipulates/provides POS data to VXT.                                                       |
| Base URL        | Backend service host URL of Data Provider.                                                              |

<span id="page-166-0"></span>Table 50 WiNE Data Endpoints Reference.

| WiNE Data Endpoints - Glossary |                                                                                       |              |                                                                     |                                                    |               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |  |
|--------------------------------|---------------------------------------------------------------------------------------|--------------|---------------------------------------------------------------------|----------------------------------------------------|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--|
| Endpoint                       | Description                                                                           | Request Type | Request Header                                                      | Request Body                                       | Response Code | Response Body                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |
| auth/                          | Response should return the connection status to specified service or to all services. | GET          | 'x-api-key'<br>(Required)<br><br>'x-service-provider'<br>(Required) |                                                    | 200           | 1)'x-service-provider': 'myService'<br>{<br>"posType": "myService",<br>"status": "Connected",<br>"production": true,<br>"message": "Already connected to myService",<br>}<br><br>2)'x-service-provider': 'ALL'<br>[<br>{<br>"posType": "myService",<br>"status": "Connected",<br>"production": true,<br>"message": "Already connected to myService",<br>},<br>{<br>"posType": "Sample Service",<br>"status": "Connected",<br>"production": true,<br>"message": "Already connected to Sample Service",<br>},<br>{<br>"posType": "CSV",<br>"status": "Connected",<br>"production": true,<br>"message": "Already connected to CSV",<br>}<br>] |  |
| WiNE Data Endpoints - Glossary |                                                                                       |              |                                                                     |                                                    | 200           | 1)'x-service-provider': 'myService'<br>{ "posType": "myService", "status": "Not Connected", "production": true, "message": "Need to sign in to myService" }<br>2)'x-service-provider': 'ALL'<br>[ { "posType": "myService", "status": "Not Connected", "production": true, "message": "Need to sign in to myService" }, { "posType": "Sample Service", "status": "Not Connected", "production": true, "message": "Need to sign in to Sample Service" }, { "posType": "CSV", "status": "Not Connected", "production": true, "message": "Need to sign in to CSV" } ]                                                                         |  |
|                                |                                                                                       |              |                                                                     |                                                    | 401           | { "message": "Unauthorized request" }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |  |
| auth/<br>disconnect            | Response<br>should return<br>the connection<br>status to<br>specified<br>service.     | GET          | 'x-api-key'<br>(Required)<br>'x-service-<br>provider'<br>(Required) |                                                    | 200           | { "posType": "myService",<br>"status": "Disconnected",<br>"message": "Successfully signed out from<br>myService",<br>}                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |  |
|                                |                                                                                       |              |                                                                     |                                                    | 200           | { "posType": "myService", "status": "Connected", "message": "Failed to sign out from myService", }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |  |
|                                |                                                                                       |              |                                                                     |                                                    | 401           | { "message": "Unauthorized request" }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |  |
| WiNE Data Endpoints - Glossary |                                                                                       |              |                                                                     |                                                    |               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |  |
| auth/<br>getAuthUrl            | Response should return a redirection URL to service authentication page.              | GET          |                                                                     |                                                    | 200           | {       "posType": "myService",       "targetUrl": "REDIRECT_URL_TO_POS_AUTH_PAGE"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | {       "message": "Service Unavailable"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |
| locations/list                 | Response should return a list of locations.                                           | GET          | 'x-api-key'<br>(Required)<br>'x-service-provider'<br>(Required)     |                                                    | 200           | [       {         "locationId": "string",         "locationName": "string",         "description": "string"         }       ]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | {       "message": "Service Unavailable"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |
| locations/<br>search           | Response should return details of specified location.                                 | POST         | 'x-api-key'<br>(Required)<br>'x-service-provider'<br>(Required)     | {       "location-<br>Id":"string"       }         | 200           | {       "locationName":"string",       "description":"string",       "address1":"string",       "address2":"string",       "city":"string",       "stateCode":"string",       "zipCode":"string",       "country":"string",       "phone":"string",       "latitude":0,       "longitude":0       }                                                                                                                                                                                                                                                                                                                                        |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | {       "message": "Service Unavailable"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |
| menus/list                     | Response should return list of menus of specified location.                           | GET          | 'x-api-key' (Required)<br>'x-service-provider' (Required)           | { "location-Id":"string" }                         | 200           | [ { "categoryName":"string", "categoryId":"string", "menuName":"string", "menuId":"string", "menuImageUrl":"string", "menuBgImageUrl":"string", "description":"string", "portions":[ { "portion":"string", "price":"string", "currency":"string", "calory":0 } ], "allergies":[ "string" ] } ]                                                                                                                                                                                                                                                                                                                                             |  |
| menus/search                   | Response should return filtered list of menus of specified location.                  | POST         | 'x-api-key' (Required)<br>'x-service-provider' (Required)           | { "menuIds":[ "string" ] }                         | 200           | [ { "categoryName":"string", "categoryId":"string", "menuName":"string", "menuId":"string", "menuImageUrl":"string", "menuBgImageUrl":"string", "description":"string", "portions":[ { "portion":"string", "price":"string", "currency":"string", "calory":0 } ], "allergies":[ "string" ] } ]                                                                                                                                                                                                                                                                                                                                             |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | { "message": "Service Unavailable" }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |  |
| WiNE Data Endpoints - Glossary |                                                                                       |              |                                                                     |                                                    |               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | {       "message": "Service Unavailable"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |
| inventory/<br>search           | Response should return filtered list of inventory of specified menus.                 | POST         | 'x-api-key'<br>(Required)<br><br>'x-service-provider'<br>(Required) | {       "menulds":[       "string"       ]       } | 200           | [       {       "menuId":"string",       "status":"string",       "quantity":0       }       ]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | {       "message": "Service Unavailable"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |
| refresh/                       | VXT Canvas will delete cached data, then fetch new data from service.                 | GET          | 'x-api-key'<br>(Required)<br><br>'x-service-provider'<br>(Required) |                                                    | 200           | [       {       "posType": "myService",       "dataRetreived": "EPOCHTIME"       }       ]                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |  |
|                                |                                                                                       |              |                                                                     |                                                    | 503           | {       "message": "Service Unavailable"       }                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |  |

## <span id="page-171-0"></span>**11. Frequently Asked Questions**

## **11.1 Extension**

Q: I click on my Application, install it, open settings and click save and then… nothing happens. The dots - loading animation is played on loop within the sidebar section.

A: Make sure your Extension JavaScript file is called index.js - otherwise it won't be recognized as an extension file.

#### Q: In extension (sidebar), there are two thumbnails/Widgets, but I have declared only one in the source code.

A: The source of the problem might lay in the "categories" variable. What causes the issue is setting the displayMode to "carousel" or providing only the name of category, as categories are displayed as carousel by default (when just category name is provided). The solution would be setting displayMode to "grid".

#### Q: My Metadata signIn buttons don't get rendered - loading animation is played on loop where there should be a "Sign In" or "Sign Out" button.

A: Make sure the /auth endpoint returns correct format and values, as VXT Canvas sends a request there before displaying the buttons and based on your server's response, it will render either "Sign In" or "Sign Out" button. If it is unable to understand your response or reach your server, it will not render the buttons.

## **11.2 Widget**

#### Q: Can Widget subscribe to get? As in: channel.subscribe('get', (payload) => ...)?

A: Widget can subscribe to whatever you want it to, but it will never receive data event. API events are specifically separated between Extension and Widget (except for "data" event, where both Widget and Extension can publish it, but the payload is very different).

#### Q: Why do we get "ready" and "play" playstates when Widget is loaded onto canvas area in VXT Canvas? Shouldn't we get the "play" playstate only when the Widget is published to screen (VXT Player)?

 A: Widget in Canvas follows Player playstates where Widget should first be initialized (on ready) and then actually run (on play).

#### <span id="page-172-0"></span>Q: After typing in a number into the numeric input box (type: "number"), it sometimes changes the value by itself.

A: Make sure the mandatory "min" and "max" properties are set and the values of numeric properties (min, max, value) are numbers, not strings.

#### Q: My Property Panel suddenly stopped working.

A: Please see if you're utilizing the media picker feature (type: "media") – if so, make sure the value is defined as a string array, not a string. If you want to display the "+" placeholder in the UI, then the default value of this property must not be an empty string "", but rather an empty array []. If you define this property as a string (and let's say you.ve put in there some default picture, for example: "value": "https://www.example.com/myimage.png", then in VXT UI, if you remove the picture, the value will return to empty, and this will cause the entire Property Panel to break. It does not happen if the value is defined as an array in the first place.

#### Q: How can I implement a button functionality in my Property Panel and detect every click?

A: Use "type": "gridImage" and leave its value as empty string for now. Inside its "list" property, define your button(s) of "type":"img". Each of them will have its own value (path to the image they are displaying). Once any of them is clicked, its value (its path to the image) will fill the "gridImage"'s value (which was initially empty). This way you can detect the click (if the value of "gridImage" is not empty string, it means the button has been clicked). To detect subsequent clicks, make sure to clear the value of "gridImage" using channel.publish("data" { type: "widgetManifest", …}) after every click.

#### Q: Can we disable or hide a Property Panel element?

A: Yes – use the "viewState" property of the element and set it to "disable" or "hide".

## **11.3 WiNE Framework**

#### Q: Is Application Name and Application Logo a part of WiNE Framework?

A: No, they are used when uploading the Application through VXT Developer Portal. WiNE Framework doesn't play any role in defining your Application's Name or Logo.

<span id="page-173-0"></span>

## **11.4 Other**

#### Q: Can we handle various business use cases inside a single Application?

A: Yes, for example you can have multiple Widgets under various categories. Moreover, you can let your Users decide, which Widgets they want to use (or which business use cases they want to follow) by implementing PIRS Settings feature.

## <span id="page-174-0"></span>**12.Useful Links**

Table 51 Useful Links.

| Description                                      | Link                                             |
|--------------------------------------------------|--------------------------------------------------|
| VXT CMS                                          | https://samsungvx.com                            |
| VXT Developer Portal                             | https://developer.samsungvx.com                  |
| SSSP/TEP API Documentation                       | https://developer.samsung.com/smarttv/signage    |
| Web Engine version support<br>verification tool. | https://caniuse.com                              |
| Description: VXT Manual                          | https://docs.samsungvx.com/docs/dashboard.action |
| Description: VXT Official Webpage                | https://vxt.samsung.com/                         |

## <span id="page-175-0"></span>**13.Appendix**

## **12.2 Table of Figures (Tables)**

| Table 1  | Accessing VXT Canvas (dashboard).                                                                                     | 12  |
|----------|-----------------------------------------------------------------------------------------------------------------------|-----|
| Table 2  | Accessing VXT Canvas (content menu).                                                                                  | 12  |
| Table 3  | Accessing VXT Canvas (content item).                                                                                  | 13  |
| Table 4  | VXT Menu - App Name Specifications.                                                                                   | 32  |
| Table 5  | VXT Menu - App Icons Specifications.                                                                                  | 32  |
| Table 6  | VXT Apps Menu - App Logo Specifications.                                                                              | 33  |
| Table 7  | VXT Apps Menu - Promotion Image Specifications.                                                                       | 34  |
| Table 8  | VXT App Details Page - App Logo Specifications.                                                                       | 35  |
| Table 9  | VXT App Details Page - App Name Specifications.                                                                       | 35  |
| Table 10 | VXT App Details Page - Content Provider Specifications.                                                               | 35  |
| Table 11 | VXT App Details Page - Promotion Images Specifications.                                                               | 36  |
| Table 12 | VXT App Details Page - Description Title Specifications.                                                              | 37  |
| Table 13 | VXT App Details Page - Description Specifications.                                                                    | 37  |
| Table 14 | Publish&Subscribe Overview.                                                                                           | 40  |
| Table 15 | Data-Driven App's Communication Flow - Metadata.                                                                      | 46  |
| Table 16 | Types of PIRS.                                                                                                        | 48  |
| Table 17 | Basics of Subscribe (extension).                                                                                      | 52  |
| Table 18 | Subscribe - Deep Dive (extension).                                                                                    | 53  |
| Table 19 | Basics of Publish (extension).                                                                                        | 53  |
| Table 20 | Publish - Deep Dive (extension).                                                                                      | 54  |
| Table 21 | Content Object - Description.                                                                                         | 55  |
| Table 22 | Content Object - Example (resourceType: "CONTENT").                                                                   | 57  |
| Table 23 | Content Object - Example (resourceType: "FOLDER").                                                                    | 57  |
| Table 24 | Categories - Display Mode                                                                                             | 60  |
| Table 25 | Methods of Defining Categories.                                                                                       | 60  |
| Table 26 | Basics of Subscribe (widget).                                                                                         | 71  |
| Table 27 | Subscribe - Deep Dive (widget).                                                                                       | 71  |
| Table 28 | Basics of Publish (widget).                                                                                           | 73  |
| Table 29 | Publish - Deep Dive (widget).                                                                                         | 74  |
| Table 30 | Advantages and Disadvantages of Using VXT Developer Portal<br>for Testing Your App in VXT Canvas.                     | 102 |
| Table 31 | Advantages and Disadvantages of Using WINE Development<br>Server and VXT Mock App for Testing Your App in VXT Canvas. | 103 |
| Table 32 | Advantages and Disadvantages of Using Virtual Screen for<br>Testing Your App in VXT Player.                           | 104 |
| Table 33 | Advantages and Disadvantages of Using Real Device for Testing<br>Your App in VXT Player.                              | 108 |
| Table 34 | Adding Tizen 4.0-6.0 Screen to VXT.                                                                                   | 109 |
| Table 35 | Adding Tizen 6.5+ Screen to VXT.                                                                                      | 112 |
| Table 36 | Adding Android Screen to VXT.                                                                                         | 114 |
| Table 37 | Adding Windows Screen to VXT.                                                                                         | 116 |
| Table 38 | Web Engine Versions.                                                                                                  | 121 |
| Table 39 | \$vxt Object Reference.                                                                                               | 133 |
| Table 40 | Channel Reference.                                                                                                    | 133 |
| Table 41 | Subscribe Events Reference.                                                                                           | 134 |
| Table 42 | Publish Events Reference.                                                                                             | 137 |
| Table 43 | Content Object Reference.                                                                                             | 138 |
| Table 44 | Category Reference.                                                                                                   | 138 |
| Table 45 | Configuration Properties Reference.                                                                                   | 138 |
| Table 46 | Configuration Objects Examples.                                                                                       | 155 |
| Table 47 | Metadata Properties Reference.                                                                                        | 163 |
| Table 48 | Metadata Objects Examples.                                                                                            | 164 |
| Table 49 | WiNE Data Endpoints Glossary Reference.                                                                               | 166 |
| Table 50 | WiNE Data Endpoints Reference.                                                                                        | 167 |
| Table 51 | Useful Links.                                                                                                         | 175 |
| Table 52 | Contact Info.                                                                                                         | 180 |

<span id="page-176-0"></span>

## **12.2 Table of Figures (Figures)**

| Figure 1  | VXT Canvas Overview.                                   | 7   |
|-----------|--------------------------------------------------------|-----|
| Figure 2  | VXT Player.                                            | 8   |
| Figure 3  | VXT Canvas Components.                                 | 13  |
| Figure 4  | VXT CMenu.                                             | 14  |
| Figure 5  | VXT POS-ready Templates.                               | 15  |
| Figure 6  | VXT Art.                                               | 15  |
| Figure 7  | VXT Widgets.                                           | 16  |
| Figure 8  | VXT Media.                                             | 16  |
| Figure 9  | VXT Text.                                              | 17  |
| Figure 10 | VXT Shapes.                                            | 17  |
| Figure 11 | VXT Library.                                           | 17  |
| Figure 12 | VXT Apps.                                              | 18  |
| Figure 13 | VXT Sidebar - Extension Output.                        | 18  |
| Figure 14 | VXT Generic Property Panel.                            | 19  |
| Figure 15 | VXT Text Element's Property Panel.                     | 19  |
| Figure 16 | VXT PIRS Property Panel.                               | 20  |
| Figure 17 | VXT PIRS Overview.                                     | 21  |
| Figure 18 | VXT PIRS Settings                                      | 22  |
| Figure 20 | VXT PIRS Settings.                                     | 22  |
| Figure 19 | VXT PIRS Extension Output.                             | 22  |
| Figure 21 | VXT PIRS Metadata.                                     | 22  |
| Figure 22 | Elements of Settings.                                  | 23  |
| Figure 23 | Elements of Extension Output.                          | 24  |
| Figure 24 | Elements of Metadata.                                  | 24  |
| Figure 25 | VXT Developer Portal Dashboard                         | 26  |
| Figure 27 | VXT Apps Status (dashboard).                           | 27  |
| Figure 26 | VXT Apps Status (apps menu).                           | 27  |
| Figure 29 | Apps Statuses.                                         | 28  |
| Figure 28 | Application Lifecycle in VXT Developer Portal.         | 28  |
| Figure 30 | VXT Menu - icons, name.                                | 31  |
| Figure 31 | VXT Apps Menu - logo, promotion image.                 | 33  |
| Figure 32 | VXT App Details Page - logo, name, content provider,   |     |
|           | promotion images, description title, description.      | 34  |
| Figure 33 | WiNE Framework Overview.                               | 38  |
| Figure 34 | Data-Driven App's Communication Flow - Metadata.       | 45  |
| Figure 35 | Data-Driven Apps Communication Flow - Edit Menu Items. | 47  |
| Figure 36 | Zip Archives Composure.                                | 49  |
| Figure 37 | Extension Files (content-driven).                      | 51  |
| Figure 38 | Extension Files (data-driven).                         | 52  |
| Figure 39 | Settings filtering for Content Driven Application.     | 61  |
| Figure 40 | Settings Filtering for Data Driven Application.        | 65  |
| Figure 41 | Orientation Filtering.                                 | 66  |
| Figure 42 | Search Query Filtering.                                | 68  |
| Figure 43 | Widget Files.                                          | 70  |
| Figure 44 | View Mode Flag.                                        | 76  |
| Figure 45 | Edit Mode Message.                                     | 77  |
| Figure 46 | Hidden Property Concept.                               | 78  |
| Figure 47 | Example Settings.                                      | 79  |
| Figure 48 | Property Panel (manifest).                             | 80  |
| Figure 49 | Property Panel (manifest and hidden).                  | 82  |
| Figure 50 | Property Panel (common and separate).                  | 84  |
| Figure 51 | Property Panel (separate only).                        | 87  |
| Figure 52 | SSSP/TEP vs PIRS.                                      | 90  |
| Figure 53 | Create App.                                            | 92  |
| Figure 54 | App Info 1.                                            | 92  |
| Figure 55 | App Info 2.                                            | 93  |
| Figure 56 | App Info3.                                             | 93  |
| Figure 57 | Upload extension.zip and widget.zip                    | 94  |
| Figure 58 | View In Canvas.                                        | 94  |
| Figure 60 | Find VXT Mock App.                                     | 100 |
| Figure 59 | Insert Your Code into VXT Mock App Shell.              | 100 |
| Figure 61 | Test Your Application on a Screen.                     | 101 |
| Figure 62 | "Samsung Demo" Watermark.                              | 102 |
| Figure 63 | Add Screen.                                            | 104 |
| Figure 64 | Open VXT Player in Your Browser.                       | 104 |
| Figure 65 | Get Pairing Code.                                      | 105 |
| Figure 66 | Insert Pairing Code and Pair Your Virtual Screen.      | 105 |
| Figure 67 | Enter Content Menu.                                    | 105 |
| Figure 68 | Add Content.                                           | 106 |
| Figure 69 | Add Your Web Content (URL).                            | 106 |
| Figure 70 | Set the Web Content to Screen.                         | 106 |
| Figure 71 | Virtual Screen and Developer Tools.                    | 107 |
| Figure 72 | Enter Content Menu.                                    | 118 |
| Figure 73 | Add Content.                                           | 119 |
| Figure 74 | Add Your Web Content (URL).                            | 119 |
| Figure 75 | Set the Web Content to Screen.                         | 119 |
| Figure 76 | SQA Process.                                           | 127 |
| Figure 77 | Technical Support Schema.                              | 131 |

## <span id="page-179-0"></span>**14.Who to Contact for More Information**

Table 52 Contact Info.

| Region        | Samsung Institute                 | Contact Info                                                                                         |
|---------------|-----------------------------------|------------------------------------------------------------------------------------------------------|
| Europe        | Samsung R&D Institute Poland      | a.honek@samsung.com<br>a.grzeczkows@samsung.com<br>m.petrynski@samsung.com<br>c.pulawski@samsung.com |
| United States | Samsung Research Tijuana          | m.regalado@samsung.com<br>e.rincon@samsung.com<br>s1.ruiz@samsung.com                                |
| Other         | Samsung R&D Institute India-Delhi | k.prabodh@samsung.com<br>devesh.ks@samsung.com<br>sumit.gautam@samsung.com                           |

## **Samsung VXT**