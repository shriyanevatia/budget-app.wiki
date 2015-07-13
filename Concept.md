# App Structure
## Input: User Actions
- Login
- Create Budget
-- Set name
-- Set categories
-- Set budget per time chunk & category
- Enter transactions

## Output: App Results
- Display daily/weekly/monthly/annual spending
- See if over or under budget for time range & category

# App Organization
## User Object
- Name
- Profile Picture
- Saved data

## Budget Object
- Name
- Categories (mutable)
- Transactions:

### Transaction Object (many of these within each Budget) 
- Category
- Amount
- Date
- Description (character limit)