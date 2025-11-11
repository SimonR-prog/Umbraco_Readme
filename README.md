

## How to create a dashboard under Content:

Create these folders. Capitalization matters on the App_Plugins folder.

```markdown
C:\Nackademin\Umbraco\EchoIntra\App_Plugins\FeedbackDashboard
```


Create files named:

```markdown
feedback-dashboard.js
umbraco-package.json
```


```js
import { html, css, LitElement } from "@umbraco-cms/backoffice/external/lit";
import { UmbElementMixin } from "@umbraco-cms/backoffice/element-api";

class FeedbackDashboard extends UmbElementMixin(LitElement) {

    static styles = css`
    :host {
      display: block;
      padding: 1.5rem;
    }
    h2 {
      margin-bottom: 1rem;
    }
    textarea {
      width: 100%;
      min-height: 100px;
      margin-bottom: 1rem;
    }
  `;

    constructor() {
        super();
        this.message = "";
    }

    render() {
        return html`
      <h2>Feedback</h2>
      <p>Use the form below to leave feedback for the admin team.</p>

      <textarea
        placeholder="Write your feedback here..."
        @input=${(e) => this.message = e.target.value}>
      </textarea>

      <button @click=${this.submitFeedback}>Submit Feedback</button>

      <p id="status"></p>
    `;
    }

    async submitFeedback() {
        const status = this.shadowRoot.getElementById("status");
        if (!this.message.trim()) {
            status.textContent = "Please enter a message first.";
            return;
        }

        // For now, just simulate saving it
        status.textContent = "Thank you! Your feedback has been received.";
        this.message = "";
    }
}

customElements.define("feedback-dashboard", FeedbackDashboard);

```
