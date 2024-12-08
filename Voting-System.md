The voting system is designed to be highly customizable, allowing administrators to configure vote events according to different requirements. This flexibility ensures that the system can adapt to a wide variety of voting scenarios. This was done as part of a Final Year Project (Final Report PDF)

## Pages Overview

The system is organized into four main pages, each serving a unique function for either administrators or voters:

1. **Vote Events Page**: Displays a list of all active vote events. Administrators can add new vote events, delete existing ones, or view event details.
   
2. **Voting Page**: Voters participate in the voting process by selecting their preferred candidates or projects. This page is customizable to support different types of voting formats (e.g., list view, gallery view).

3. **Results Page**: After the voting period ends, voters can view the aggregated results of the vote event. The results can be displayed in different formats, such as charts or tables.

4. **Manage Vote Event Page**: This page is used by administrators to configure settings and manage the data related to vote events. Administrators can modify configurations like vote type, role weights, and candidate displays.

---

## Customization Features

The voting system provides various customization options that allow administrators to adjust settings and tailor the voting process to meet their specific needs. Below are the key customization features:

### 1. **Vote Event Configuration**
   - **Vote Type**: Administrators can define the type of voting system (e.g., single vote, multiple votes).
   - **Role Weights**: If the vote event involves different roles (e.g., internal vs. external voters), administrators can assign different weightings to votes based on roles.
   - **Candidate Display Type**: The presentation format of candidates can be configured, allowing for different display modes such as gallery, list, or table.
   - **Vote Limits**: Set minimum and maximum votes required before users can submit their votes.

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

The **Component Factory Pattern** is used to dynamically generate and render components based on configuration options. More on this here (link)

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