import os
from datetime import datetime, timedelta
try:
    import openai
except ImportError:
    print("Please install the openai library: pip install openai")
    exit(1)

# Initialize OpenAI client (Ensure your OPENAI_API_KEY environment variable is set)
# Alternatively, replace os.getenv with your actual key string: "your-api-key"
client = openai.OpenAI(api_key=os.getenv("OPENAI_API_KEY", "YOUR_API_KEY_HERE"))

def generate_study_plan(topic, total_days, hours_per_day):
    """
    Uses AI to generate a highly structured study plan broken down by days.
    """
    prompt = (
        f"Create a highly detailed, step-by-step daily study planner for learning '{topic}'.\n"
        f"The study plan must span exactly {total_days} days, assuming {hours_per_day} hours of study per day.\n"
        f"Break it down day-by-day (e.g., Day 1, Day 2) with specific sub-topics, goals, and a mini-review milestone every few days."
    )
    
    print(f"\n🧠 Thinking... Designing your personalized plan for '{topic}'...")
    
    try:
        response = client.chat.completions.create(
            model="gpt-4o-mini", # Cost-effective and incredibly smart for planning
            messages=[
                {"role": "system", "content": "You are an expert academic advisor and smart study assistant."},
                {"role": "user", "content": prompt}
            ],
            temperature=0.7
        )
        return response.choices[0].message.content
    except Exception as e:
        return f"An error occurred while generating the plan: {str(e)}"

def save_plan_to_markdown(topic, plan_text):
    """
    Saves the generated plan nicely into a markdown file.
    """
    filename = f"Smart_Study_Plan_{topic.replace(' ', '_')}.md"
    with open(filename, "w", encoding="utf-8") as f:
        f.write(f"# 📚 Smart Study Plan: {topic}\n")
        f.write(f"*Generated on: {datetime.now().strftime('%Y-%m-%d')}*\n\n")
        f.write(plan_text)
    print(f"✅ Success! Your plan has been saved to: {filename}")

def main():
    print("=========================================")
    print("🤖 Welcome to the AI Smart Study Planner 🤖")
    print("=========================================")
    
    # User Inputs
    topic = input("Enter the subject or topic you want to study: ").strip()
    if not topic:
        print("Topic cannot be empty!")
        return
        
    try:
        days = int(input("How many days do you have to prepare/learn this?: "))
        hours = float(input("How many hours can you commit per day?: "))
    except ValueError:
        print("❌ Invalid input! Please enter numbers for days and hours.")
        return

    # Generate Plan
    raw_plan = generate_study_plan(topic, days, hours)
    
    # Display Plan
    print("\n" + "="*40)
    print("🎯 YOUR GENERATED STUDY PLAN")
    print("=========================================")
    print(raw_plan)
    print("=========================================\n")
    
    # Save output
    save_plan_to_markdown(topic, raw_plan)

if __name__ == "__main__":
    main()
