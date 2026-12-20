# Access Signal

A fictional event notice says where to request accommodations. An update closes that inbox. Which instruction is current? Access Signal helps a volunteer spot what needs a human check before posting.

## Try it locally

Open `index.html` in a current Chromium-based browser. No install, account, API key, or network connection is required. Use the built-in fictional examples; don’t paste real names, addresses, or disability details.

1. Select **Example: instructions listed**. The result says instructions appear and asks you to verify the route and deadline.
2. Append ` Same-day correction: that inbox has closed.` and select **Review notice**. The result switches to **Human review needed** and highlights the exact correction.
3. Try **Example: no contact yet** to see how the tool distinguishes missing information from conflict.

## How it works

A small in-browser classifier learns patterns from 18 synthetic labeled examples. Rules check that a concrete route is actually tied to a request and prevent a ready-looking result for explicitly withdrawn routes. The highlighted wording is copied from the notice. It is not a generated fact. OpenAI ChatGPT assisted with the prototype and testing.

## What was tested

On the eight synthetic examples held back from frozen v3, it matched 5/8 evaluator labels versus 3/8 for a keyword baseline. In that set it had zero false-ready results versus two for the comparator. The subsequent v3.1 correction changed only the known withdrawn-route decision across 24 synthetic regression cases; the learned scores did not change. These cases were evaluator-agent labeled, not sampled real notices or human-validated accuracy. We also checked the before/after flow in local Windows Chrome using a pointer and Enter, and verified the controls remained inside a 375-pixel viewport.

Access Signal does not verify whether a route works, whether a venue is accessible, or whether a notice complies with any requirement. Use the original notice and verify with the organizer.
