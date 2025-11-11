

## How to create a dashboard under Content:

### Create these folders. 

Capitalization matters on the App_Plugins folder.

```markdown
C:\Nackademin\Umbraco\EchoIntra\App_Plugins\FeedbackDashboard
```


### Create files named:

```markdown
feedback-dashboard.js
umbraco-package.json
```

### Add the following code:

In feedback-dashboard.js.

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

And in umbraco-package.json.

```json
{
  "$schema": "../../umbraco-package-schema.json",
  "name": "Feedback Dashboard",
  "version": "1.0.0",
  "extensions": [
    {
      "type": "dashboard",
      "alias": "feedback.dashboard",
      "name": "Feedback Dashboard",
      "element": "/App_Plugins/FeedbackDashboard/feedback-dashboard.js",
      "elementName": "feedback-dashboard",
      "weight": 20,
      "meta": {
        "label": "Feedback",
        "pathname": "feedback"
      },
      "conditions": [
        {
          "alias": "Umb.Condition.SectionAlias",
          "match": "Umb.Section.Content"
        }
      ]
    }
  ]
}
```
