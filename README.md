# Sample-ai-agent-
"This project is an AI agent built using Python that can perform basic tasks like answering questions, processing user input, and automating simple workflows."
# Simple AI Agent (Fixed for non-interactive environments)
# This version avoids input() to prevent OSError in sandboxed environments
# It supports both interactive mode (if available) and scripted mode

import time

class SimpleAgent:
    def __init__(self, name="AI Agent"):
        self.name = name
        self.memory = []

    def think(self, user_input: str) -> str:
        # Very basic "AI" logic (replace with real model API)
        text = user_input.lower()
        if "hello" in text:
            return "Hi! How can I help you?"
        elif "time" in text:
            return f"Current time is {time.ctime()}"
        elif "bye" in text:
            return "Goodbye!"
        else:
            return "I'm still learning. Can you rephrase that?"

    def run_scripted(self, inputs):
        """Run the agent on a predefined list of inputs (safe for sandbox)."""
        print(f"{self.name} started in scripted mode.\n")
        outputs = []
        for user_input in inputs:
            print(f"You: {user_input}")

            if user_input.lower() == "exit":
                print("Agent stopped.")
                break

            self.memory.append(user_input)
            response = self.think(user_input)
            outputs.append(response)
            print(f"{self.name}: {response}\n")

        return outputs

    def run_interactive(self):
        """Run interactively (may fail in restricted environments)."""
        print(f"{self.name} started. Type 'exit' to stop.\n")
        try:
            while True:
                user_input = input("You: ")
                if user_input.lower() == "exit":
                    print("Agent stopped.")
                    break

                self.memory.append(user_input)
                response = self.think(user_input)
                print(f"{self.name}: {response}\n")
        except OSError:
            print("Interactive input is not supported in this environment.")


# ----------------------
# Basic Tests (IMPORTANT)
# ----------------------

def run_tests():
    agent = SimpleAgent()

    test_inputs = [
        "hello",
        "what is the time",
        "random question",
        "bye",
        "exit"
    ]

    outputs = agent.run_scripted(test_inputs)

    assert outputs[0] == "Hi! How can I help you?"
    assert "Current time is" in outputs[1]
    assert outputs[2] == "I'm still learning. Can you rephrase that?"
    assert outputs[3] == "Goodbye!"

    print("\nAll tests passed! ✅")


if __name__ == "__main__":
    agent = SimpleAgent()

    # Default to scripted mode to avoid errors
    demo_inputs = [
        "hello",
        "time",
        "tell me something",
        "bye",
        "exit"
    ]

    agent.run_scripted(demo_inputs)

    # Run tests
    run_tests()