

The Habit Tracker CLI includes a safe "demo" mode that uses a separate database (`demo_habits.db`). This allows you to explore all features of the application with a rich set of pre-loaded data without affecting your personal habit data.

## The Demo Workflow

The demo environment has a simple, three-step lifecycle: **start**, **use**, and **reset**.

### 1. Start the Demo Environment

This is the first command you should run. It will create the `demo_habits.db` file and populate it with over a dozen sample habits and two months of completion history.

```bash
habit demo start
```
If the demo database already exists, this command will notify you and do nothing.

### 2. Use the Demo Commands

Once the demo is started, you can use any of the standard commands by prefixing them with `demo`. All operations will be performed on the demo database.

**Examples:**
```bash
# List all habits in the demo environment
habit demo list

# See the summary of the demo data
habit demo analyze --show summary

# Add a new habit to the demo database
habit demo add "My Demo Habit"

# Checkoff a habit in the demo database
habit demo checkoff "Weekly Review"
```

### 3. Reset the Demo Environment

If you want to start over with a fresh set of fixtures, you can reset the environment. This command simply deletes the `demo_habits.db` file. If you do so, you will have a new set of completion timestamps. it will also be different from the previous one because it is loaded in a dynamic way.

```bash
habit demo reset
```
After resetting, you will need to run `habit demo start` again to recreate it.