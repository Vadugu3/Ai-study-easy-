# Ai-study-easy-
import streamlit as st
from datetime import datetime, timedelta
import pandas as pd

st.set_page_config(page_title="AI Study Planner with Formulas", layout="centered")
st.title("📘 AI-Based Study Planner")
st.write("Generate personalized study plan with topics, formulas, and exam dates.")

# -------- FORMULA & TOPIC DATABASE FOR 12TH SCIENCE --------
DEFAULT_CONTENT = {
    "Physics": {
        "important": ["Electrostatics", "Current Electricity", "Optics", "Atomic Physics"],
        "easy": ["Kinematics", "Laws of Motion", "Work Energy"],
        "formulas": [
            "Coulomb's law: F = k |q1 q2| / r²",
            "Ohm's law: V = I R",
            "Lens formula: 1/f = 1/v - 1/u",
            "Faraday's law: EMF = -dΦ/dt",
            "Bohr energy: En = -13.6 Z² / n² eV"
        ]
    },
    "Chemistry": {
        "important": ["Coordination Compounds", "Electrochemistry", "Organic Reactions"],
        "easy": ["Mole Concept", "Atomic Structure", "Periodic Table"],
        "formulas": [
            "Molarity: M = moles / L",
            "pH = -log[H⁺]",
            "Nernst eq: E = E° - (RT/nF) ln Q",
            "ΔG = ΔH - TΔS",
            "Rate = k [A]^m [B]^n"
        ]
    },
    "Biology": {
        "important": ["Genetics", "Biotechnology", "Human Reproduction"],
        "easy": ["Cell Structure", "Plant Physiology", "Ecosystem"],
        "formulas": [
            "Monohybrid ratio: 3:1",
            "Dihybrid ratio: 9:3:3:1",
            "Hardy-Weinberg: p² + 2pq + q² = 1",
            "DNA replication: Semiconservative"
        ]
    },
    "Data Structures": {
        "important": ["Trees", "Graphs", "Hashing"],
        "easy": ["Arrays", "Stacks", "Queues"],
        "formulas": ["Time Complexity: O(n log n)", "Big O Notation"]
    },
    "AI": {
        "important": ["Neural Networks", "Bayes Theorem"],
        "easy": ["Search Algorithms"],
        "formulas": ["Bayes: P(A|B) = P(B|A)P(A)/P(B)", "Accuracy = TP+TN / Total"]
    },
    "Java": {
        "important": ["OOP", "Multithreading"],
        "easy": ["Syntax", "Arrays"],
        "formulas": []
    }
}

# -------- USER INPUT --------
name = st.text_input("Student Name")

subjects_input = st.text_area(
    "Enter Subjects (comma separated)",
    placeholder="Physics, Chemistry, Biology"
)

weak_subjects_input = st.text_area(
    "Weak Subjects (comma separated)",
    placeholder="Physics"
)

hours_per_day = st.number_input(
    "Study Hours per Day",
    min_value=1,
    max_value=12,
    value=4
)

# -------- SUBJECT WISE EXAM DATES --------
subject_exam_dates = {}
subject_list = []
if subjects_input:
    subject_list = [s.strip() for s in subjects_input.split(",") if s.strip() != ""]
    st.subheader("Enter Exam Date for Each Subject")
    for sub in subject_list:
        exam_date = st.date_input(f"{sub} Exam Date", min_value=datetime.today().date(), key=f"date_{sub}")
        subject_exam_dates[sub] = exam_date

weak_list = [w.strip() for w in weak_subjects_input.split(",") if w.strip() != ""]

# -------- GENERATE STUDY PLAN --------
if st.button("Generate Study Plan with Formulas"):
    if name == "" or not subject_list:
        st.error("Please enter Student Name and Subjects")
    else:
        plan = {}
        remaining_hours = hours_per_day

        # Allocate hours: more to weak subjects
        for sub in subject_list:
            if sub in weak_list:
                plan[sub] = 2
                remaining_hours -= 2

        other_subjects = [s for s in subject_list if s not in weak_list]
        if other_subjects:
            per_sub = max(1, remaining_hours // len(other_subjects))
            for sub in other_subjects:
                plan[sub] = per_sub

        st.success(f"✅ Study Plan for {name}")

        # -------- DETAILED TABLE WITH FORMULAS --------
        st.subheader("📊 Detailed Daily Study Table with Formulas")

        current_date = datetime.today().date()
        rows = []

        for sub in subject_list:
            hrs = plan.get(sub, 0)
            exam_date = subject_exam_dates.get(sub)
            day_name = current_date.strftime("%A")

            # Get content for this subject
            content = DEFAULT_CONTENT.get(sub, {"important": [], "easy": [], "formulas": []})
            important_topics = ", ".join(content["important"]) or "—"
            easy_topics = ", ".join(content["easy"]) or "—"
            formulas = "; ".join(content["formulas"][:3]) + "..." if content["formulas"] else "—"  # Top 3 formulas

            rows.append({
                "Date": current_date,
                "Day": day_name,
                "Subject": sub,
                "Hours": hrs,
                "Exam": exam_date,
                "Important Topics": important_topics,
                "Easy Topics": easy_topics,
                "Key Formulas": formulas,
                "Priority": "🔴 Weak" if sub in weak_list else "🟢 Normal"
            })
            current_date += timedelta(days=1)

        df = pd.DataFrame(rows)
        st.dataframe(df, use_container_width=True, hide_index=True)

        # -------- FORMULA EXPANDER FOR DETAILS --------
        st.subheader("📝 Full Formulas by Subject")
        for sub in subject_list:
            if DEFAULT_CONTENT.get(sub, {}).get("formulas"):
                with st.expander(f"🔬 {sub} - All Formulas", expanded=False):
                    formulas_list = DEFAULT_CONTENT[sub]["formulas"]
                    for i, formula in enumerate(formulas_list, 1):
                        st.latex(formula.replace("=", "\\="))  # Render as math
                    st.info(f"Focus on these {len(formulas_list)} key formulas daily!")

        # -------- STUDY TIPS --------
        st.subheader("🧠 Study Tips")
        st.write("• **Weak subjects first** + practice 2-3 formulas daily.")
        st.write("• Important topics → Full study | Easy topics → Quick revision.")
        st.write("• Write formulas 5x each + solve 1 problem per formula.")

        st.balloons()
        st.info("✨ All the best for your 12th Board Exams! 🎯")[web:30][web:47][memory:1]
