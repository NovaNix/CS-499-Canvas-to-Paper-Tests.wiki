Michael Nix, Emily Palmer, Sarah Singhirunnusorn, Samuel Garcia 

University of Alabama - Huntsville | CS 499 - 2/21/2025



# Introduction

## 1.1 Description

Our product is an assessment creation application that allows users to create, modify, and manage various types of assessments, including quizzes and tests. The user can export created assessments as printable Word documents and seamlessly integrate them with Canvas, a web-based learning management system. The application leverages Canvas’s Question and Test Interoperability (QTI) capabilities to import and export assessment files, allowing for the seamless conversion of online assessment into high-quality, hard-copy test materials. 

## 1.2 Objectives

- **QTI File Management**: Facilitate the import and export of QTI files between the application and Canvas.
- **User Interface Development**: Design a user-friendly interface that enables users to create, manage, import, and export various types of assessments.
- **Assessment Data Management**: Enable users to create, modify, and delete quizzes, question banks, and individual questions.
- **Test Generation**: Generate quizzes and answer keys in the format of a Word document.
- **Question Usage Tracking**: Maintain a history of question usage to help users effectively manage content and avoid the use of repetitive questions.

## 1.3 Development Items

- **1.3.1 Essentials**
    - Comprehensive QTI file handling, including import and export functionality.
    - Full CRUD (Create, Read, Update, Delete) operations for managing assessments and question banks.
    - Word document generation for assessments and their answer keys with consistent, proper formatting.
    - Basic user interface for seamless assessment management.
- **1.3.2 Enhancements**
    - Advanced data storage, including database integration for improved data management.
    - Expanded question type support and enhanced question tracking capabilities.
    - Improved user interface and experience, with collaborative features for multi-user use.
    
---
# **System Architecture**

## 2.1 Architectural Approach

The system follows a Model-View Architecture (MVA), ensuring a clear separation between data management, user interaction, and presentation. This modular approach enhances maintainability, scalability, and flexibility by allowing each component to be developed, tested, and modified independently.  As a result, the system can efficiently adapt to updates and seamlessly integrate future enhancements.

- **2.1.1 Model** 
The Model serves as the core of the application, encapsulating all data structures, core functionality, and system operations. It is responsible for managing data integrity, handling core system processes, and ensuring seamless interaction between system components.
    - Data Management: Defines and manages all core data types (see Section 3.2).
    - Core Functionality: Includes key operations, such as:
        - QTI Parsing: Extracts and processes question data from QTI files, converts it into structured formats, and exports quizzes for Canvas compatibility
        - Quiz Management: Facilitates the creation, modification, and organization of quizzes and associated questions, ensuring proper configuration based on user-defined parameters.
        - Document Generation: Produces structured Word documents for assessments and assessment keys, ensuring consistent and proper formatting.
        - Usage Tracking: Maintains a history of question usage to support better content organization and prevents redundancy.
- **2.1.2 View** 
The View manages the user interface, ensuring an intuitive, efficient, and responsive presentation of the system’s data. It is responsible for user interaction, data presentation, and communication with the Model.
    - User Interaction: Provides essential UI elements, such as buttons and menus, allowing users to:
        - Create, modify, and delete quizzes.
        - Import QTI files.
        - Generate Word documents.
    - Data Presentation: Displays system data in a clear and user-friendly manner, including:
        - Organized views of quizzes and question banks.
        - Status messages and real-time feedback for user actions.
    - Communication with the Model: Facilitates interactions between the UI and the Model to execute system operations:
        - When a user imports a QTI file, the View sends it to the Model for parsing and processing.
        - When a user modifies a quiz (e.g., adding or removing questions), the View triggers updates in the Model to reflect changes in the data.

![Image](https://github.com/user-attachments/assets/ead653a6-000f-445e-8b86-a0e2d264adf7)

## 2.2 Modular Overview

- **2.2.1 Core Module** 

The Core Module serves as the foundation of the application, managing quizzes, question banks, questions, and answers while ensuring data integrity and system-wide operations. It facilitates efficient data handling across all stages of assessment creation, modification, and export, acting as the backbone of the system’s functionality.

- **2.2.2 UI Module** 

The UI Module provides a graphical user interface (GUI) for managing assessments on the Windows platform. It delivers an intuitive, user-friendly experience, enabling users to create, modify, manage, and delete assessments while maintaining seamless integration with the Core module for data updates.

- **2.2.3 QTI Module** 

The QTI Module is responsible for parsing, processing, and managing QTI (Question and Test Interoperability) files, the standard format of online assessments. This module plays a key role in importing and exporting quiz-related data, ensuring seamless integration with external systems like Canvas, while preserving the accuracy and structure of quiz content and metadata.

- **2.2.4 Word Module** 

The Word Module manages the creation, formatting, and export of the created assessments in a Word document format. It enables users to generate structured, printable versions of assessments, ensuring consistent formatting that aligns with user-defined requirements for professional and well-organized test materials.

![Image](https://github.com/user-attachments/assets/09f3545b-80ac-4153-825b-14b41e245383)

## 2.3 Integration and Compatibility

- **2.3.1 External System Integration**
    - Canvas LMS Integration: Uses QTI (Question and Test Interoperability) standards to import/export files containing assessment content and metadata.
    - Microsoft Word Export: Supports Word document generation for created assessments, while ensuring proper format and structure for efficient distribution.
- **2.3.2 File Format Compatibility**
    - QTI File Handling: Supports the QTI XML files.
    - Word Document Generation: Uses .docx format for exporting assessments
- **2.3.3 System Requirements and Environment Compatibility**
    - Operating System: Designed primarily for Windows platforms.
    - Software Dependencies: Requires Microsoft Word (or compatible word processor) for document exports.

## 2.4 Scalability and Performance

- **2.4.1 Scalability** 

    The system is built to scale efficiently, handling increased user demands and growing data volumes through:

    - Modular Architecture: The Model-View Architecture (MVA) allows independent development, testing, and scaling of components without affecting the entire system.
    - Efficient Data Management: Optimized handling of quiz data and QTI files ensures fast processing and minimal system overhead, even with large assessments.
    - Potential Database Integration (future scalability): While the system currently manages data in-memory, future iterations may integrate a SQL database for persistent storage, supporting multi-user environments and centralized assessment storage.
- **2.4.2 Performance**

    To ensure efficient system operations, the following performance optimizations are implemented: 

    - Optimized QTI Parsing: Utilizes efficient XML processing techniques to quickly parse and extract assessment data while minimizing memory usage.
    - Efficient Word Document Generation: Streamlines formatting and content structuring to ensure fast, properly formatted document exports without unnecessary processing overhead.
    - Resource Management: Implements memory optimization and caching strategies to improve overall system responsiveness.

---
# Data Design

## 3.1 Introduction

This section outlines the key modules that make up the application, detailing their functionality, structure, and role within the system. Each module is designed to handle specific tasks essential to the application's operation. The following sub-sections provide an in-depth look at the core system logic, user interface, QTI file handling, and Word document export functionality, along with the classes that implement each module.

## 3.2 Core Module

The Core Module serves as the foundation of the application, containing the core data types that define the fundamental structures of the application. It enables efficient storage, retrieval, and manipulation of assessment-related data.

- **3.2.1 Core Module Classes**
    - `Project` - A container for a set of Question Banks and Quizzes.
    - `Question` -   A question to be used on a quiz.
    - `Answer` - An answer to a Question.
    - `Quiz` - A dynamically generated quiz that pulls Questions from QuestionBanks.
    - `QuestionBank` - A collection of Questions that can be used when generating quizzes.
    - `App` - The central management point of the application. It contains the start of the application, and it responsible for starting the UI and managing some global state.

## 3.3 UI Module

The UI Module delivers the graphical user interface (GUI) that enables users to create, manage, and modify quizzes and question banks through an intuitive layout. It ensures that all user interactions are seamlessly integrated with the rest of the application while maintaining a smooth user experience. 

- **3.3.1 UI Module Classes**
The UI follows a tree structure, where elements are organized for efficient navigation and interaction.
    - `BankHostPanel` - Creates a JPanel that contains the quiz bank JList, add and remove buttons, and JTable containing the bank’s questions and answers.
    - `BankPanel` - Creates the JPanel that contains the JList of quiz bank names.
    - `CreateBankDialog` - Creates a frame that allows the user to enter a name for a new quiz bank.
    - `ImportQTIDialog` - Creates a frame that will allow the user to import the QTI file from their file system.
    - `QuestionTable` - Creates a JPanel that contains a table of the quiz bank questions and answers.
    - `RemoveBankDialog` - Creates a frame that ensures the user is deleting the correct quiz bank they selected.
    - `UIManager` - The central manager for the user interface.

## 3.4 QTI Module

The QTI Module is responsible for parsing, processing, importing, and exporting assessments in the QTI (Question and Test Interoperability) format, ensuring seamless compatibility with Canvas. This module is divided into two sub-modules:

1. QTI Import Module – Extracts and processes quiz data from QTI files, ensuring structured integration with the application.
2. QTI Export Module – Converts internal project data into QTI file format for seamless export and interoperability with Canvas.
- **3.4.1 QTI Import Submodule Classes**
    - `QTIReader` - An object responsible for reading QTI files and extracting the information contained inside.
    - `QTIImportManager` - This class manages the unzipping of the QTI files and stores the extracted files in a temporary directory.
    - `QTIContents` - A container for the contents extracted from a QTI file
    - `QTIManifestFileParser` - Parses the manifest file.
    - `QTIManifestFileProcessor` - Extracts the files paths of the quiz assessment and quiz info from the parsed manifest file.
- **3.4.2 QTI Export Submodule Classes**
    - `QTIWriter` - An object responsible for writing Projects to QTI files.

## 3.5 Word Module

The Word Module is responsible for generating, formatting, and exporting assessments and their answer keys as Microsoft Word documents. It ensures that assessments are structured, readable, and optimized for printing and physical distribution. 

- **3.5.1 Word Module Classes**
    - `WordExporter` - Interface for writing to the Word file.
    - `LabelWriter` - Writes the labels to the Word file.
    - `QuestionWriter` - Writes the questions to the Word file.
    - `AnswerWriter` - Writes the answers to the Word file.

---
# **GUI Design**

## 4.1 GUI Description

The Graphical User Interface (GUI) is designed to provide an intuitive, efficient, and user-friendly experience for managing assessments. Our goal is to develop an interface that is clear, accessible, and responsive, allowing users to easily create, modify, and organize quizzes and question banks.

## 4.2 GUI Designs

Below are some of the initial designs of the GUI, providing a visual representation of the intended layout and functionality. These designs are subject to change as development progresses and user feedback is incorporated.

- **4.2.1 Main Dashboard**
    
    ![Image](https://github.com/user-attachments/assets/a6d02435-626d-40ce-8d11-11462b2d78b7)
    

- **4.2.2 Adding a Quiz Bank**
    
    ![Image](https://github.com/user-attachments/assets/369238be-e901-4baf-8cef-1d7551d0bc41)
    

- **4.2.3 Import and Export File Management**
    
    ![Image](https://github.com/user-attachments/assets/3db92fe9-4f0c-4f74-9a84-cbcb007621a6)
    
---
# Use Case

## 5.1 Overview

As the application was conceptualized, the analysis of use cases provided insight into the overarching program flow across various nominal scenarios. By outlining the key interactions between the user and the application, the use case framework helped define how the different modules should integrate and function together.

## 5.2 Exemplary Use Case

- **5.2.1 Importing a QTI File**
    - **User:** Starts the application.
    - **System:** Displays the main dashboard.
    - **User:** Clicks on the "Import" menu option.
    - **System:** Opens the file selection dialog.
    - **User:** Selects a QTI file from their file system.
    - **System:** Creates an import process instance.
    - **System:** Verifies that a file has been selected and enables the import button.
    - **User:** Clicks the "Import" button to confirm.
    - **System:** Parses the file using the QTI Reader.
    - **System:** Extracts quiz content and stores it in the Core Data Model.
    - **System:** Updates the UI to reflect the imported quiz data.
    
    Alternative Flows:
    
    Invalid File Selection 
    
    - **User:** Selects an invalid file.
    - **System:** Displays an error message and prompts the user to select a valid QTI file.
    
    Import Cancellation
    
    - **User:** Closes the file selection dialog without selecting a file.
    - **System:** Returns to the main dashboard without importing anything.

***INSERT DIAGRAM HERE***

## 5.3 Limitations and Constraints

- **5.3.1 Functional Limitations**
    - Limited Question Types - The system supports a set of question types that are defined and used by the Canvas environment, thus the system might not be compatible with more complex types of questions.
    - Single-User Mode - The system does not have any features that support collaboration between multiple users.
    - Local Storage - Assessments are stored locally.
- **5.3.2 Technical Constraints**
    - Windows Compatibility - The application is designed to run on Windows PCs.
    - QTI File Support - Currently, the system only supports QTI format for importing and exporting assessment data files.
- **5.3.3 External Dependencies**
    - Microsoft Word - The Word Module relies on Microsoft Word for exporting assessments in .docx format.
    - Canvas Integration - The QTI import/export feature is designed for Canvas LMS and may not be fully compatible with other learning management systems (LMS).

---
# Error Handling and Testing Strategy

## 6.1 Error Handling

Error handling is a critical component of the application, ensuring that unexpected issues do not cause system failures or data corruption. The system employs a structured error management approach to maintain stability, provide meaningful feedback to the user, and facilitate debugging for developers.

- **6.1.1 Logging Mechanism**
    
    To track the system’s performance and diagnose issues effectively, the application implements a logging and monitoring system.
    
    - Utilizes Log4j (or similar Java logging frameworks) to capture errors, warnings, and system events.
    - Logs are categorized by severity level (INFO, WARN, ERROR, FATAL) for easy debugging.
    - Stored in log files that can be accessed for troubleshooting and performance analysis.
- **6.1.2 Error Report and Debugging**
    - Users receive friendly error messages when issues occur, preventing system crashes.
    - Detailed error logs assist developers in identifying and resolving bugs efficiently.

## 6.2 Testing Strategy

The testing strategy ensures that the application functions correctly, efficiently, and reliably across different scenarios. Therefore, we implemented a structured approach to unit testing, integration testing, and user acceptance testing.

- **6.2.1 Unit Testing**
    - Use JUnit for Java-based unit tests.
    - Focuses on individual components such as QTI file parsing, Word document generation, and specific UI interactions.
- **6.2.2 Integration Testing**
    - Ensure that different modules (Core, UI, QTI, and Word modules) work together properly.
    - Verify data consistency when importing/exporting assessments.
- **6.2.3 Function Testing**
    - Validate essential operations such as creating quizzes, importing QTI files, and exporting Word documents.
    - Ensure user workflows function as expected.
- **6.2.4 Performance Testing**
    - Test system response times, especially when handling large assessment data files.
    - Identify potential bottlenecks and optimizations.
- **6.2.5 User Acceptance Testing (UAT)**
    - Conducted with end users to ensure the interface is intuitive, functional, and meets their requirements.
    - Collect feedback to improve usability and performance.

---
# Software Framework

## 7.1 Software Tools

This section outlines the tools and technologies used in the development, testing, and deployment of the application. These tools facilitate code implementation, version control, dependency management, and collaboration.

- Programming Language: Java
- Build Tool: Maven
- Version Control: GitHub
- Integrated Development Environment (IDE): NetBeans and Eclipse
- Testing Framework: JUnit (for unit testing)

## 7.2 Software Environment

The following system environment and dependencies are required for the application to run and function properly:

- Operation System: Windows 10 or later
- Software Dependencies:
    - Zip4J
    - JAXB
    - Apache POI
    - JAnsi
    - Logback Classic
    - Jackson Core
    - Jackson Annotations
    - Jackson Databind
    - JUnit


## 7.3 Deployment and Maintenance Strategy

The deployment and maintenance strategy ensures that the application remains stable, up-to-date, and accessible to users, with consistent updates, bug fixes, and performance improvement.

- **7.3.1 CI/CD Pipelines**
    - Build Automation - GitHub Actions automatically builds the project on each code push, ensuring that new commits do not introduce breaking changes.
    - Automated Testing - Runs unit and integration tests before merging changes into the main branch. Developers are notified of any failing tests.
    - Deployment Pipeline - Distributes application updates through installable builds or package managers. Supports rollback mechanisms in case of failed updates.
    - Ongoing Maintenance - Plan for regular updates to enhance performance and compatibility, ensuring long-term stability and user satisfaction.