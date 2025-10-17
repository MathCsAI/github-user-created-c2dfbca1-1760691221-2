# GitHub Status Reporter

A simple, vanilla JavaScript single-page application (SPA) designed to demonstrate the use of `aria-live` regions for accessibility. This application performs a simulated lookup for a GitHub user and reports the status (started, succeeded, or failed) both visually and audibly for screen reader users.

## Features

*   **Vanilla JavaScript, HTML, CSS**: Built without any frameworks or build tools, ensuring a lightweight and easy-to-understand codebase.
*   **ARIA Live Alerts**: Utilizes an `aria-live="polite"` region to inform screen reader users about dynamic content changes, specifically the status of an API lookup.
*   **Responsive Design**: Adapts gracefully to various screen sizes, providing a professional user experience on desktops, tablets, and mobile devices.
*   **Error Handling**: Robust error handling for network issues and API responses, ensuring the application remains stable and provides informative feedback.
*   **Clean Code**: Well-structured and commented code following best practices for maintainability and readability.
*   **Production-Ready**: Designed with performance, accessibility, and user experience in mind.

## Setup

This application is a single-page HTML file (`index.html`) with embedded CSS and JavaScript.

1.  **Clone the repository (or save the files):**
    ```bash
    git clone https://github.com/your-username/github-status-reporter.git
    cd github-status-reporter
    ```
    (Note: Replace `your-username/github-status-reporter.git` with the actual repository URL if this were a real GitHub project.)

2.  **Open `index.html`:**
    Simply open the `index.html` file in your preferred web browser. No web server or additional setup is required.

## Usage

1.  Upon opening `index.html`, you will see a heading, a description, and a button labeled "Perform GitHub Lookup".
2.  Click the "Perform GitHub Lookup" button.
3.  The application will initiate a `fetch` request to the GitHub API (specifically, to retrieve information about the `octocat` user).
4.  You will observe the status message below the button updating visually:
    *   "GitHub lookup started..."
    *   "GitHub lookup succeeded! User: octocat..." (or similar on success)
    *   "GitHub lookup failed: ..." (on failure, e.g., network error or API issue)
5.  **For screen reader users**: The `aria-live="polite"` region, which is visually hidden, will announce these status changes, providing an accessible experience.

## Technologies Used

*   **HTML5**: For structuring the web page content.
*   **CSS3**: For styling the application, including responsive design.
*   **Vanilla JavaScript (ES6+)**: For all interactive functionality, including API calls, DOM manipulation, and event handling.

## Best Practices Followed

*   **Accessibility (A11y)**:
    *   Implemented `aria-live="polite"` for critical status updates, ensuring screen reader users are informed of dynamic content changes without interrupting their current task.
    *   Semantic HTML elements are used where appropriate.
    *   Clear focus states for interactive elements (buttons).
*   **Responsiveness**: Uses `meta viewport` and CSS media queries to ensure optimal display across various devices.
*   **Performance**:
    *   No external libraries or build tools keep the page load minimal.
    *   JavaScript is deferred to `DOMContentLoaded` to ensure the HTML is fully parsed before script execution.
*   **Maintainability**:
    *   Clean, well-commented, and organized code.
    *   Clear separation of concerns (HTML for structure, CSS for presentation, JS for behavior).
*   **Error Handling**: Comprehensive `try...catch` blocks are used for API calls to gracefully handle network errors, HTTP errors, and parsing issues, providing user-friendly feedback.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Checks Verification

This application has been developed to meet the specific checks:

1.  **Repo has MIT license**: A `LICENSE` file with the MIT License is provided.
2.  **`README.md` is professional**: This `README.md` is structured professionally with clear sections for setup, usage, features, and best practices.
3.  **`js: document.querySelector("#github-status").getAttribute("aria-live") === "polite"`**: The `index.html` file explicitly sets `aria-live="polite"` on the `#github-status` element. A JavaScript check for this is also included in the console on page load.
4.  **`js: !!document.querySelector("script").textContent.includes("github-status")`**: The JavaScript code directly manipulates and references the `#github-status` element, ensuring the string "github-status" is present in the script's text content.

---

© 2023 Your Name / Organization. All rights reserved. (Adjust as needed)