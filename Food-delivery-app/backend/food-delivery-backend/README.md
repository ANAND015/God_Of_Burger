### Step 1: Initialize the Project

1. **Create a new directory for your project:**
   ```bash
   mkdir food-delivery-backend
   cd food-delivery-backend
   ```

2. **Initialize a new Node.js project:**
   ```bash
   npm init -y
   ```

3. **Install necessary dependencies:**
   ```bash
   npm install express mongodb dotenv
   npm install --save-dev typescript ts-node @types/node @types/express
   ```

4. **Initialize TypeScript:**
   ```bash
   npx tsc --init
   ```

### Step 2: Project Structure

Create the following directory structure:

```
food-delivery-backend/
├── src/
│   ├── lib/
│   │   └── mongodb.ts
│   ├── routes/
│   │   └── foodRoutes.ts
│   ├── models/
│   │   └── FoodItem.ts
│   ├── controllers/
│   │   └── foodController.ts
│   ├── .env
│   ├── app.ts
├── package.json
├── tsconfig.json
```

### Step 3: Create Necessary Files

1. **Create `.env` file:**
   ```plaintext
   MONGODB_URI=mongodb://localhost:27017/foodDelivery
   NODE_ENV=development
   ```

2. **Create `src/lib/mongodb.ts`:**
   (Use the code you provided in the initial context.)

3. **Create `src/models/FoodItem.ts`:**
   ```typescript
   import { Schema, model } from 'mongoose';

   const foodItemSchema = new Schema({
     name: { type: String, required: true },
     description: { type: String, required: true },
     price: { type: Number, required: true },
     imageUrl: { type: String, required: true },
   });

   const FoodItem = model('FoodItem', foodItemSchema);
   export default FoodItem;
   ```

4. **Create `src/controllers/foodController.ts`:**
   ```typescript
   import { Request, Response } from 'express';
   import FoodItem from '../models/FoodItem';

   export const getFoodItems = async (req: Request, res: Response) => {
     try {
       const foodItems = await FoodItem.find();
       res.json(foodItems);
     } catch (error) {
       res.status(500).json({ message: error.message });
     }
   };

   export const createFoodItem = async (req: Request, res: Response) => {
     const foodItem = new FoodItem(req.body);
     try {
       const savedItem = await foodItem.save();
       res.status(201).json(savedItem);
     } catch (error) {
       res.status(400).json({ message: error.message });
     }
   };
   ```

5. **Create `src/routes/foodRoutes.ts`:**
   ```typescript
   import { Router } from 'express';
   import { getFoodItems, createFoodItem } from '../controllers/foodController';

   const router = Router();

   router.get('/food', getFoodItems);
   router.post('/food', createFoodItem);

   export default router;
   ```

6. **Create `src/app.ts`:**
   ```typescript
   import express from 'express';
   import mongoose from 'mongoose';
   import dotenv from 'dotenv';
   import foodRoutes from './routes/foodRoutes';
   import clientPromise from './lib/mongodb';

   dotenv.config();

   const app = express();
   app.use(express.json());

   app.use('/api', foodRoutes);

   const startServer = async () => {
     try {
       await clientPromise;
       console.log('Connected to MongoDB');
       const PORT = process.env.PORT || 5000;
       app.listen(PORT, () => {
         console.log(`Server is running on port ${PORT}`);
       });
     } catch (error) {
       console.error('Error connecting to MongoDB:', error);
     }
   };

   startServer();
   ```

### Step 4: Update `tsconfig.json`

Make sure your `tsconfig.json` includes the following settings:

```json
{
  "compilerOptions": {
    "target": "ES6",
    "module": "commonjs",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "outDir": "./dist"
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

### Step 5: Run the Project

1. **Compile TypeScript files:**
   ```bash
   npx tsc
   ```

2. **Run the server:**
   ```bash
   node dist/app.js
   ```

### Step 6: Test the API

You can use tools like Postman or curl to test your API endpoints:

- **GET** `/api/food` - Retrieve all food items.
- **POST** `/api/food` - Create a new food item (send JSON in the body).

### Conclusion

You now have a basic backend setup for a Food Delivery application using Node.js, Express, MongoDB, and TypeScript. You can expand this project by adding more features, such as user authentication, order management, and more.