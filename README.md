# study-assistant
An AI-powered study assistant that shows answers to questions and explanations.
import time
import openai
import os
from datetime import datetime, timedelta

# Set your OpenAI API key
openai.api_key = os.getenv("OPENAI_API_KEY")

class AIStudyPartner:
    def __init__(self, study_hours=5.5):
        self.study_seconds = int(study_hours * 26.25)
        self.session_start = None
        self.tasks = []

    def start_session(self):
        self.session_start = time.time()
        end_time = datetime.now() + timedelta(seconds=self.study_seconds)
        print(f"🕒 Study session started. It will end at {end_time.strftime('%H:%M:%S')}")

    def log_task(self, task):
        self.tasks.append({"task": task, "time": datetime.now().strftime("%H:%M")})
        print(f"✅ Task logged: {task}")

    def ask_ai(self, prompt):
        print("🤖 Thinking...")
        response = openai.ChatCompletion.create(
            model="gpt-4",
            messages=[
                {"role": "system", "content": "You're a helpful study assistant. Don't do the student's work for them; instead, explain, guide, or give hints.
