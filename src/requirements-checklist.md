# Requirements Quality Checklist

Use this checklist to review and validate your functional requirements before finalizing them.

## 📋 Pre-Writing Checklist

### Project Foundation

- [ ] **Clear project purpose** - The business need is well-defined
- [ ] **Defined scope** - What's included and excluded is clear
- [ ] **Identified stakeholders** - All relevant parties are listed
- [ ] **Success criteria** - Measurable goals are established
- [ ] **User personas** - Target users are well-characterized

---

## ✅ Requirements Quality Checklist

### Clarity and Specificity

- [ ] **Unambiguous language** - Each requirement has only one interpretation
- [ ] **Specific actions** - Requirements describe concrete behaviors, not vague concepts
- [ ] **Complete sentences** - Each requirement is a full, grammatically correct statement
- [ ] **Consistent terminology** - Same terms used consistently throughout
- [ ] **No implementation details** - Focus on "what", not "how"

### Measurability and Testability

- [ ] **Testable** - Each requirement can be verified through testing
- [ ] **Measurable** - Quantifiable criteria where applicable (e.g., "within 3 seconds")
- [ ] **Observable** - Requirements describe behaviors that can be observed
- [ ] **Acceptance criteria** - Clear conditions for requirement completion

### Completeness

- [ ] **All user roles covered** - Requirements address all identified user types
- [ ] **Edge cases included** - Error conditions and boundary cases are specified
- [ ] **Data requirements** - All necessary data storage and processing is covered
- [ ] **Integration points** - External system interactions are defined
- [ ] **Business rules** - All relevant constraints and logic are documented

### User Focus

- [ ] **User perspective** - Written from the user's point of view
- [ ] **User value** - Each requirement provides clear user benefit
- [ ] **User scenarios** - Real-world usage patterns are covered
- [ ] **Accessibility** - Requirements consider diverse user needs

---

## 🎯 SMART Framework Validation

For each requirement, verify it meets SMART criteria:

### Specific

- [ ] **Clear subject** - Who/what is performing the action
- [ ] **Clear action** - What exactly will happen
- [ ] **Clear object** - What is being acted upon
- [ ] **No vague terms** - Avoid words like "user-friendly", "efficient", "good"

### Measurable

- [ ] **Quantifiable metrics** - Numbers, percentages, time limits
- [ ] **Testable criteria** - Can be verified through testing
- [ ] **Observable outcomes** - Results can be seen or measured

### Achievable

- [ ] **Realistic scope** - Can be accomplished with available resources
- [ ] **Technical feasibility** - Within current technology capabilities
- [ ] **Resource availability** - Sufficient time, budget, and personnel

### Relevant

- [ ] **Business alignment** - Supports business objectives
- [ ] **User value** - Provides clear benefit to users
- [ ] **Project scope** - Within defined project boundaries

### Time-bound

- [ ] **Timing specified** - When applicable, includes time constraints
- [ ] **Priority indicated** - Relative importance is clear
- [ ] **Dependencies noted** - Prerequisites are identified

---

## 📝 Language Quality Checklist

### Recommended Language Patterns

- [ ] **Use "shall" for mandatory requirements**
- [ ] **Use "should" for preferred requirements**
- [ ] **Use "may" for optional capabilities**
- [ ] **Use active voice** - "The system shall..." not "It shall be..."
- [ ] **Use present tense** - "The system displays..." not "The system will display..."

### Language to Avoid

- [ ] **No "could", "might", "maybe"** - Too uncertain
- [ ] **No "nice to have", "would be cool"** - Not actionable
- [ ] **No "as much as possible"** - Not measurable
- [ ] **No "user-friendly"** - Too vague
- [ ] **No implementation details** - Focus on behavior, not technology

---

## 🔍 Common Issues to Check

### Vague Requirements

- [ ] **"The system should be fast"** → **"The system shall respond within 2 seconds"**
- [ ] **"Users can manage data"** → **"Users can create, edit, and delete their profile information"**
- [ ] **"The interface should be intuitive"** → **"New users shall complete basic tasks without training"**

### Missing Information

- [ ] **Who can perform the action?** - Specify user roles
- [ ] **When does this happen?** - Include triggers and conditions
- [ ] **What are the constraints?** - Include validation rules and limits
- [ ] **What happens if it fails?** - Include error handling

### Implementation Details

- [ ] **"The system shall use MySQL database"** → **"The system shall store data persistently"**
- [ ] **"The system shall use REST API"** → **"The system shall provide programmatic access"**
- [ ] **"The system shall use React framework"** → **"The system shall provide interactive user interface"**

---

## 📊 Requirements Structure Checklist

### Organization

- [ ] **Logical grouping** - Related requirements are grouped together
- [ ] **Hierarchical numbering** - Clear numbering system (1.1, 1.2, 1.2.1)
- [ ] **Consistent format** - Same structure for similar requirement types
- [ ] **Cross-references** - Dependencies between requirements are noted

### Documentation

- [ ] **Requirement ID** - Unique identifier for each requirement
- [ ] **Priority level** - High/Medium/Low classification
- [ ] **Source** - Which stakeholder or business need drives this requirement
- [ ] **Status** - Draft/Review/Approved/Implemented

---

## 🚨 Red Flags to Watch For

### Immediate Issues

- [ ] **Requirements that can't be tested**
- [ ] **Requirements that contradict each other**
- [ ] **Requirements outside project scope**
- [ ] **Requirements with no clear user benefit**
- [ ] **Requirements that are too complex for one statement**

### Warning Signs

- [ ] **Too many requirements** - May indicate scope creep
- [ ] **Very detailed requirements** - May include implementation details
- [ ] **Requirements without acceptance criteria**
- [ ] **Requirements that only describe happy path**
- [ ] **Requirements written by developers for developers**

---

## ✅ Final Validation

### Stakeholder Review

- [ ] **Business stakeholders approve** - Requirements meet business needs
- [ ] **Technical team confirms feasibility** - Requirements are technically achievable
- [ ] **End users validate** - Requirements match user expectations
- [ ] **QA team confirms testability** - Requirements can be verified

### Document Quality

- [ ] **Consistent formatting** - Professional appearance
- [ ] **Complete sections** - All template sections are filled
- [ ] **Version control** - Document versioning is in place
- [ ] **Review process** - Clear approval workflow established

---

## 📈 Continuous Improvement

### Regular Reviews

- [ ] **Monthly requirement reviews** - Keep requirements current
- [ ] **Stakeholder feedback collection** - Gather input regularly
- [ ] **Lessons learned documentation** - Capture what works well
- [ ] **Template updates** - Improve based on experience

### Metrics to Track

- [ ] **Requirements change rate** - How often requirements are modified
- [ ] **Test coverage** - Percentage of requirements covered by tests
- [ ] **Stakeholder satisfaction** - Feedback on requirements quality
- [ ] **Project success rate** - Correlation between requirements quality and project success

---

**Remember**: This checklist is a tool to improve requirements quality, not a rigid set of rules. Adapt it to your project's specific needs and organizational context.
