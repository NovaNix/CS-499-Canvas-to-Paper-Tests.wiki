# Architectural Design Document

Michael Nix, Emily Palmer, Sarah Singhirunnusorn, Samuel Garcia 

University of Alabama - Huntsville | CS 499 - 2/21/2025



# Table of Contents

**Section 1: Introduction** 

1.1 Description 

1.2 Objectives

1.3 Development Items

1.3.1 Essential Items 

1.3.2 Enhancement Items 

**Section 2: System Architecture**

2.1 Architectural Approach

2.1.1 Model

2.1.2 View

2.2 Modular Overview 

2.2.1 Core Module

2.2.2 UI Module 

2.2.3 QTI Module 

2.2.4 Word Module

2.3 Integration and Compatibility 

2.3.1 External System Integration

2.3.2 File Format Compatibility

2.3.3 System Requirements and Environment Compatibility

2.4 Scalability and Performance 

2.4.1 Scalability 

2.4.2 Performance

**Section 3: Data Design** 

3.1 Introduction 

3.2 Domain Model 

3.3 User Interface 

3.4 QTI Handling 

3.5 Word Exportation 

**Section 4: GUI Design** 

**Section 5: Use Case**

5.1 Analysis 

5.2 Exemplary Use Case 

5.3 Limitations and Constraints

**Section 6: Software Framework** 

6.1 Software Tools

6.2 Software Environment 

6.3 Deployment and Maintenance 

6.3.1 CI/CD Pipelines 

**Section 7: Error Handling and Testing Strategy** 

7.1 Error Handling 

7.1.1 Logging and Monitoring 

**7.2 Testing Strategy** 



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

## 2.2 Modular Overview

- **2.2.1 Core Module** 
The Core Module serves as the foundation of the application, managing quizzes, question banks, questions, and answers while ensuring data integrity and system-wide operations. It facilitates efficient data handling across all stages of assessment creation, modification, and export, acting as the backbone of the system’s functionality.
- **2.2.2 UI Module** 
The UI Module provides a graphical user interface (GUI) for managing assessments on the Windows platform. It delivers an intuitive, user-friendly experience, enabling users to create, modify, manage, and delete assessments while maintaining seamless integration with the Core module for data updates.
- **2.2.3 QTI Module** 
The QTI Module is responsible for parsing, processing, and managing QTI (Question and Test Interoperability) files, the standard format of online assessments. This module plays a key role in importing and exporting quiz-related data, ensuring seamless integration with external systems like Canvas, while preserving the accuracy and structure of quiz content and metadata.
- **2.2.4 Word Module** 
The Word Module manages the creation, formatting, and export of the created assessments in a Word document format. It enables users to generate structured, printable versions of assessments, ensuring consistent formatting that aligns with user-defined requirements for professional and well-organized test materials.

***INSERT DIAGRAM HERE***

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
- **3.4.1 QTI Import Module Classes**
    - `QTIReader` - An object responsible for reading QTI files and extracting the information contained inside.
    - `QTIImportManager` - This class manages the unzipping of the QTI files and stores the extracted files in a temporary directory.
    - `QTIContents` - A container for the contents extracted from a QTI file
    - `QTIManifestFileParser` - Parses the manifest file.
    - `QTIManifestFileParser` - Extracts the files paths of the quiz assessment and quiz info from the parsed manifest file.
- **3.4.2 QTI Export Module Classes**
    - `QTIWriter` - An object responsible for writing Projects to QTI files.

## 3.5 Word Module

The Word Module is responsible for generating, formatting, and exporting assessments and their answer keys as Microsoft Word documents. It ensures that assessments are structured, readable, and optimized for printing and physical distribution. 

- **3.5.1 Word Module Classes**
    - `WordExporter` - Interface for writing to the Word file.
    - `LabelWriter` - Writes the labels to the Word file.
    - `QuestionWriter` - Writes the questions to the Word file.
    - `AnswerWriter` - Writes the answers to the Word file.



# **GUI Design**

hi



# Use Case