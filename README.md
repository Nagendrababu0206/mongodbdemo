# MongoDB Demo

This repository contains simple MongoDB scripts for seeding and cleaning sample ecommerce data.

## Files
- `happy.mongodb.js` - inserts sample contacts, products, and orders into the `ecommerce` database
- `delete.mongodb.js` - removes delivered orders from the `orders` collection

## Commands

### Run the seed script
Open the script in VS Code and run it with the MongoDB extension or use your preferred MongoDB shell:

```bash
mongosh < happy.mongodb.js
```

### Run the delete script
```bash
mongosh < delete.mongodb.js
```

### Git commands
```bash
git add .
git commit -m "Initial MongoDB demo files"
git push origin main
```
