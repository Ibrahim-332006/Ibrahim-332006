```python
# ------------------------------------------------------
# 👋 Hi there, I'm Ibrahim Mohamed
# ------------------------------------------------------

class IbrahimMohamed:
    def __init__(self):
        self.name = "Ibrahim Mohamed"
        self.role = "Data Analyst | Python & C++ Developer"
        self.languages = ["Python 🐍", "C++ ⚙️", "SQL 🧾"]
        self.tools = [
            "Pandas", "NumPy", "Matplotlib", "Seaborn",
            "Jupyter Notebook", "Excel", "Power BI", "Git", "VS Code"
        ]
        self.socials = {
            "GitHub": "https://github.com/Ibrahim_mohamed",
            "LinkedIn": "https://www.linkedin.com/in/ibrahim-shaheen-34b801366",
            "Instagram": "https://www.instagram.com/iprahem_mohamed",
            "Facebook": "https://www.facebook.com/share/1CX5W7YbfA/?mibextid=wwXIfr",
            "Telegram": "https://t.me/iprahem_mohamed"
        }

    def say_hi(self):
        print(f"Hi, I'm {self.name} — a passionate {self.role}!")
        print("I love exploring data, finding insights, and turning numbers into stories 📊.")
        print("\n🚀 Skills & Tools:")
        for tool in self.tools:
            print(f"  - {tool}")
        print("\n🌍 Connect with me:")
        for name, link in self.socials.items():
            print(f"  🔗 {name}: {link}")

me = IbrahimMohamed()
me.say_hi()

