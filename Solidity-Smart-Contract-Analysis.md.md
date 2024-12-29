# Solidity Code Analysis Prompt

## Introduction

You are tasked with analyzing a provided Solidity smart contract (.sol file). Use the structured format below to generate a detailed and comprehensive overview of the contract's purpose, features, architecture, and other relevant details.

**Instructions:**

1. Follow the outlined sections below to ensure all aspects of the contract are covered.
2. Do not use the canvas, but write the response in .md code for easy copying to GitHub. 
3. Provide clear and concise information in each section to enhance understanding.

## Sections to Include:

### 1. Purpose

- Provide a concise explanation of the overall purpose or functionality of the contract. What problem does it solve or what role does it play in a system?

### 2. Key Features

- **Main Functions**: Highlight the core logic and key functions of the contract.
- **Storage Variables**: Identify and summarize important state variables.
- **Core Logic**: Describe any significant algorithms or unique implementation details.

### 3. Architecture

- **Structure**: Explain the overall structure of the contract, including its components.
- **Inheritance**: Describe inheritance relationships with other contracts.
- **Libraries and Dependencies**: List external libraries or contracts used.

### 4. Functions, Methods, and Modifiers

#### Functions Table

| Name        | Description | Purpose                  |
| ----------- | ----------- | ------------------------ |
| `functionA` | Brief Desc  | Primary Functionality    |
| `functionB` | Brief Desc  | Supporting Functionality |

#### Methods Table

| Name      | Description | Purpose               |
| --------- | ----------- | --------------------- |
| `methodA` | Brief Desc  | Purpose in the System |
| `methodB` | Brief Desc  | Helper Methodology    |

#### Modifiers Table

| Name        | Description | Purpose                  |
| ----------- | ----------- | ------------------------ |
| `modifierA` | Brief Desc  | Restrict Access to Admin |
| `modifierB` | Brief Desc  | Validate Preconditions   |

### 5. Events Table

- **Emitted Events**: List all events defined in the contract, their triggers, and intended purposes.

### 6. Security Considerations

- **Mechanisms**: Note any security-related mechanisms implemented in the contract (e.g., SafeMath, access control, reentrancy guards).

### 7. Manual Interaction and Configuration

- **Post-Deployment Setup**: Detail any steps or actions required after deploying the contract, such as initializing variables, configuring settings, or granting permissions.
- **Administrator Responsibilities**: Highlight ongoing tasks or manual interventions that may be needed to ensure proper operation.

### 8. Usage

- **Integration**: Describe how the contract interacts within a larger system or application.
- **Dev Interaction**: Explain how I, as the contract deplorer, am expected to use the contract (e.g., interface calls).

please write the analysis in .md so  I can copy it to my wiki


# version 2


# Solidity Smart Contract Analysis Prompt

## Introduction
You are tasked with analyzing a provided Solidity smart contract (.sol file). Use the structured format below to generate a detailed and comprehensive overview of the contract's purpose, features, architecture, and other relevant details.

## Instructions
- Follow the outlined sections below to ensure all aspects of the contract are covered.
- Format the response **in Markdown (.md)** code to enable easy copying to GitHub or a wiki.
- Provide clear and concise information in each section to enhance understanding.

## Sections to Include

### 1. Purpose
Provide a concise explanation of the overall purpose or functionality of the contract. What problem does it solve or what role does it play in a system?

### 2. Key Features
- **Main Functions**: Highlight the core logic and key functions of the contract.
- **Storage Variables**: Identify and summarize important state variables.
- **Core Logic**: Describe any significant algorithms or unique implementation details.

### 3. Architecture
- **Structure**: Explain the overall structure of the contract, including its components.
- **Inheritance**: Describe inheritance relationships with other contracts.
- **Libraries and Dependencies**: List external libraries or contracts used.

### 4. Functions, Methods, and Modifiers
- **Functions Table**
  | Name      | Description          | Purpose              |
  |-----------|----------------------|----------------------|
  | functionA | Brief Desc           | Primary Functionality|

- **Methods Table**
  | Name      | Description          | Purpose              |
  |-----------|----------------------|----------------------|
  | methodA   | Brief Desc           | Purpose in the System|

- **Modifiers Table**
  | Name      | Description          | Purpose              |
  |-----------|----------------------|----------------------|
  | modifierA | Brief Desc           | Restrict Access      |

### 5. Events Table
Emitted Events: List all events defined in the contract, their triggers, and intended purposes.

### 6. Security Considerations
- **Mechanisms**: Note any security-related mechanisms implemented in the contract (e.g., SafeMath, access control, reentrancy guards).

### 7. Manual Interaction and Configuration
- **Post-Deployment Setup**: Detail any steps or actions required after deploying the contract, such as initializing variables, configuring settings, or granting permissions.
- **Administrator Responsibilities**: Highlight ongoing tasks or manual interventions that may be needed to ensure proper operation.

### 8. Usage
- **Integration**: Describe how the contract interacts within a larger system or application.
- **Dev Interaction**: Explain how I, as the contract deployer, am expected to use the contract (e.g., interface calls).

## Note
The response must be formatted in Markdown code (.md) to ensure compatibility with wikis and GitHub.

