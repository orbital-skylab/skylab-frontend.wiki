The voting system is designed to be highly customizable, allowing administrators to configure vote events according to different requirements. This flexibility ensures that the system can adapt to a wide variety of voting scenarios. This was done as part of a Final Year Project, and the final report pdf can be found [here](https://dl.comp.nus.edu.sg/items/803da681-380b-4c28-8161-0c4c07a75abe) (Login with your NUS email and password).

## Pages Overview

The system is organized into four main pages, each serving a unique function for either administrators or voters:

1. **Vote Events Page**: Displays a list of vote events. Administrators can add new vote events, delete existing ones, or view event details.
   
2. **Voting Page**: Voters participate in the voting process by selecting their preferred candidates (projects). This page is customizable to support different types of candidate displays (e.g., list view, gallery view).

3. **Results Page**: After the voting period ends, voters can view the aggregated results of the vote event.

4. **Manage Vote Event Page**: This page is used by administrators to configure settings and manage the data related to vote events. Administrators can modify configurations like candidate displays, role weights, and candidate displays.

---

## Customization Features

The voting system provides various customization options that allow administrators to adjust settings and tailor the voting process to meet their specific needs. Below are the key customization features:

### 1. **Candidates Display Customization**
   - **Display Formats**: The voting page supports customizable candidate displays. This includes options such as:
     - **Gallery View**: Candidates are displayed with images in a grid format.
     - **List View**: A simple, text-based list of candidates.
     - **Table View**: Displays candidates and their details in a tabular format.

### 2. **Role Weights Customization**
   - **Roles**: Weights can be adjusted for the different roles. This includes options such as:
     - **Administrator**: System admin.
     - **Mentor**: One of the roles in Orbital.
     - **Adviser**: One of the roles in Orbital.
     - **Student**: One of the roles in Orbital.
     - **Public**: This role is for all external voters.

### 3. **Results Page Customization**
   - **Results Display Mode**: Administrators can choose how the results will be displayed. This includes options such as:
     - **Display limit**: Limit the results to the top few
     - **Show/Hide Rank**: Choose to show or hide rankings
     - **Show/Hide Vote**: Choose to show or hide the number of votes the project received
     - **Show/Hide Points**: Choose to show or hide the points the project has after applying weights to votes
     - **Show/Hide Points Percentage**: Choose to show or hide the percentage of total points

---

## Handling Customization

### React Component-Driven Architecture

The system is built with a **React component-driven architecture**, which is central to the flexibility and customization of the voting pages and event management interfaces. Each part of the system is broken down into small, reusable components that can be dynamically rendered based on the configurations provided by administrators.

### Component Factory Pattern

The **Component Factory Pattern** is used to dynamically generate and render components based on configuration options. More on this [here](https://github.com/orbital-skylab/skylab-frontend/wiki/Component-Factory)

### Customization Options to Component Mapping Object

Customization is achieved by mapping configuration options to specific React components through a central mapping object.

Example:
```
const DISPLAY_OPTIONS: Record<DISPLAY_TYPES, DisplayOption> = {
  [DISPLAY_TYPES.NONE]: {
    component: VotingForm,
    description:
      "No candidates will be displayed. Voters will have to enter the project ids (separated by commas) into a textbox to vote.",
  },
  [DISPLAY_TYPES.TABLE]: {
    component: VoteCandidateTable,
    description:
      "Display candidates in a tabular format with id and name shown.",
  },
  [DISPLAY_TYPES.GALLERY]: {
    component: VotingGalleryGrid,
    description:
      "Display candidates in a gallery grid with images of their posters, their names, and ids.",
  },
};
```
Each Enum value for the candidate display option is mapped to their respective React component. Additional details, such as description of each option in the example given can be added to the mapping if needed.

## Component Tree
Common components like wrappers, buttons, text fields, etc are not shown
### Pages
![image](https://github.com/user-attachments/assets/ee5cd1fb-a3ca-4e83-bbbb-5cb9a8fd4dd1)

![image](https://github.com/user-attachments/assets/ac6e2328-4189-44e9-a8a5-f6da5c3d20ea)
![image](https://github.com/user-attachments/assets/6a92108e-6631-41e9-abca-403a5392740e)
![image](https://github.com/user-attachments/assets/21c98729-2737-448f-aa9a-44e1e6e96866)
### Manage vote event page tabs
![image](https://github.com/user-attachments/assets/8f55ed39-9c3e-4200-8e0b-643db821568f)
![image](https://github.com/user-attachments/assets/c6b20f03-b3d2-4039-a677-76bca6d887a0)
![image](https://github.com/user-attachments/assets/a0d90b2d-ac33-41f0-a546-fff4e5bad63a)
![image](https://github.com/user-attachments/assets/0ac74511-7951-4589-82b1-8f2fca79ebab)

