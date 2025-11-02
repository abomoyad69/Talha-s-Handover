# Adding Features to Runtime

"New is always better, right?" Well, not always - but in Runtime's case, it actually is. Here's why and how to do it right.

## Success Stories

Recent features that followed this approach:
- [Landing Page](../concepts/landing-page.md) - New survey entry point
- Web Integration Service - External system integration

## The Golden Rule: Isolation First

When adding a feature, make your code:
1. As standalone as possible
2. Work in isolation from existing code
3. Have clear boundaries

## Working with Legacy Code

Sometimes you HAVE to touch the old Runtime functions. When you do:

1. First, think: "What do we already have?"
2. Work AROUND the existing code, don't change it
3. Add your code as clean extensions

### Real Example

Check out commit [a252c48](a252c4487e38d70cfa5396d58650d517e2f0b906) in `public/scripts/*.js`:

Key files to study:
```javascript
// Added as clean extensions:
function updateQuestionsValues()    // How to add new functionality
function callWebService()           // Clean service integration
var WebServiceButtonTemplate       // Template addition pattern
```

## The Rules of the Game

### Always Do
1. **Check Existing Code**
   - Someone might have already solved your problem
   - Don't create new patterns for solved problems

2. **Scope Your Changes**
   - Keep new code in its own space
   - Only affect your feature's functionality
   - Don't mess with existing behavior

3. **Name Things Well**
   - Use clear, descriptive names
   - Remember: Someone else will maintain this
   - Your future self will thank you

### Pro Tips
- Use feature flags when possible
- Document your integration points
- Keep a changelog of your additions

