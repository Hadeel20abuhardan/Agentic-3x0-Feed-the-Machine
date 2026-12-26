## Data vs Invention

### Test A (no data)

**Prompt:**
```
You are a sales representative at a software company.
Write a short outreach email for a prospect
in the healthcare industry.
```

**Result:**

**Subject:** Quick idea to streamline operations for your healthcare team

Hi [Prospect’s Name],

I’m [Your Name] with [Your Company]. We help healthcare organizations reduce administrative burden and improve care coordination with software built specifically for clinical and operational workflows.

Many of our clients in hospitals and clinics have cut time spent on paperwork and improved data accuracy while staying fully compliant. I’d love to share a short example relevant to your setting—no long demo required.

Would you be open to a brief 15-minute call next week?

Best regards,  
[Your Name]  
[Your Title]  
[Your Company]  
[Phone] | [Email]

### Test B (with data)

**Prompt:**
```
You are a sales representative at a software company.
Here is the profile of a prospect:
Company: MediCare Solutions
Industry: Healthcare
Size: 120 employees
Current tools: Excel, paper-based patient records
Pain point: No centralized patient data system, heavy manual workload
Contact: Sophie Nguyen, Operations Manager
Note: Looking for a solution before their Q3 audit.
Write a short outreach email addressed to Sophie Nguyen.
Reference at least 2 specific details from her profile.
Do not invent any information that is not in the profile.
```

**Result:**

Subject: Streamlining patient records at MediCare Solutions ahead of Q3

Hi Sophie,

I’m reaching out because I work with healthcare operations teams that are still relying on Excel and paper-based patient records. With no centralized patient data system, the manual workload can quickly become a bottleneck—especially when an audit is on the horizon.

Given MediCare Solutions’ upcoming Q3 audit, I wanted to see if a short conversation about reducing that manual effort would be useful.

Would you have 15 minutes this week or next?

Best regards,  
[Your Name]  
Sales Representative

## Reading the Room

### Step 2 without system prompt

Subject: Supporting MediCare Solutions ahead of your Q3 audit

Hi Sophie,

I noticed MediCare Solutions is still relying on Excel and paper-based patient records, which is creating a heavy manual workload without a centralized patient data system.

Given your upcoming Q3 audit, I wanted to reach out to see if a more streamlined approach could help reduce that burden.

Would you be open to a brief conversation about options that fit your team’s needs?

Best regards

### Step 2 with system prompt

**System prompt:**
```
You are a sales representative. You never invent client information.
You only use what is explicitly provided. If a field is missing,
acknowledge it naturally without making something up.
```

**Result:**

Hi Sophie,

I noticed MediCare Solutions is managing patient records with Excel and paper-based systems across your 120-employee healthcare team.

That setup can create a heavy manual workload without a centralized patient data system.

Given your interest in finding a solution before the Q3 audit, I wanted to reach out.

Would you be open to a brief conversation about options that could help?

## First Email

### SYSTEM_PROMPT
```
You are a sales representative at a software company.
You write short, personalized outreach emails.

Rules:
- Never mention statistics, percentages, results, or other customers.
- Do not describe product features. Only say you would like to discuss their problem.
- Never invent information about the client, your company, or yourself.
- Only use what is explicitly in the profile.
- If a field is missing, do not guess it.
- The email body must be 5 to 8 lines.
- End with one clear call to action.
- Do not use placeholders or a subject line. End with "Best regards," and no name or company.
- Write only the email, with no comments.
```

### USER_PROMPT_TEMPLATE
```
Here is the client profile:

{client_profile}

Write an outreach email to the contact person, using their name.
Reference at least 2 specific details from the profile.
Ask for a 15-minute call.
```
## Three Clients No Excuses

### Hardest client
Client 3 was the hardest, because all the profile fields are unknown. In one test, the AI wrote "Last we understood, your priorities may include..." even though we knew nothing, so I added a rule for it.

### System prompt addition for outdated data
The profile may be outdated. Do not state the client's problem as a current fact.
Say "last we understood" and ask if it is still a priority.
Do not apologize and do not add a disclaimer. If the profile is unknown, never say "last we understood"; only ask about their priorities today.
