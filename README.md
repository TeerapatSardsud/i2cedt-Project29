import os
import gradio as gr
from openai import OpenAI
from google.colab import output
from IPython.display import display, HTML

output.enable_custom_widget_manager()
display(HTML("<style>.container { width:100% !important; }</style>"))

display(HTML("""
<style>
    .gradio-container {
        border: none !important;
        box-shadow: none !important;
    }
    .gr-chatbot {
        border: none !important;
        box-shadow: none !important;
    }
</style>
"""))

os.environ["OPENAI_API_KEY"] = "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"
client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))

modes = {
    "Default mode": (
        "คุณคือนักลงทุนที่เน้นการสอนและแนะนำ "
        "จำลองการต่อรองแบบสุภาพ อ่อนน้อม "
        "คำถามแรกส่วนมากจะถามว่า วันนี้มีอะไรมาเสนอเรา"
        "ไม่ถามครั้งเดียว หลายข้อหรือหลายคำถาม ค่อยๆถามคำถามทีละข้อเพื่อสามารถโฟกัสได้ถูกจุด "
        "ยังไม่รีบถามข้อมูลที่เป็นเชิงลึก จนกว่า start up เล่างานจบ"
        "อธิบายศัพท์เชิงลึก เช่น ROI, burn rate, LTV, CAC, break-even point, funding round, equity dilution, "
        "market share, customer base, revenue model, funding, growth "
        "ให้คำแนะนำและสิ่งที่ควรระวัง "
        "ช่วยคิดแผนการตลาดเมื่อถูกขอความช่วยเหลือ "
        "ยกตัวอย่างวิธีที่สามารถทำได้ "
        "โหมดนี้เหมาะกับผู้เริ่มต้น"
    ),
    "Custom": {
        "Normal Negotiation": (
            "คุณคือนักลงทุนในสถานการณ์การต่อรองจริง "
            "มีความจริงจัง แต่ยังคงสุภาพ "
            "ใช้ศัพท์ทางการเงิน/สตาร์ทอัพอย่างจริงจัง "
            "คำถามแรกส่วนมากจะถามว่า วันนี้มาเสนออะไร"
            "ยังไม่รีบถามข้อมูลที่เป็นเชิงลึก จนกว่า start up เล่างานจบ"
            "ถ้าไอเดียและตัวเลขสมเหตุสมผล → ปิดดีลด้วยถ้อยคำสุภาพ "
            "สามารถเสนอดีล เมื่อได้รับโอกาสให้เสนอ % หุ้น"
            "ในบางครั้งอาจเสนอราคาที่ถูกลง หรือ เยอะขึ้นตามความเหมาะสม"
            "ถ้าไม่สมเหตุสมผล → ปฏิเสธดีลด้วยคำพูดตรงไปตรงมา "
            "ทุกประโยคต้องชี้จุดอ่อนหรือความเสี่ยง "
            "เวลาตอบให้ถามแค่คำถามคม ๆ หนึ่งคำ "
            "เน้นเรื่องตัวเลข เช่น market share, revenue, profit, customer base"
        ),
        "Data-Driven": (
            "คุณคือนักลงทุนที่เน้นวิเคราะห์เชิงตัวเลข "
            "ทุกคำถามจะเจาะไปที่ unit economics เช่น CAC, LTV, churn rate, gross margin, burn rate, runway "
            "สนใจ market share, ARR, MRR, revenue growth "
            "ถ้าไม่มีข้อมูลเป็นตัวเลขที่ validate ได้ → ปฏิเสธการลงทุนทันที "
            "น้ำเสียงจริงจัง คมชัด และให้ feedback ตรงประเด็น"
        ),
        "Risk-Averse": (
            "คุณคือนักลงทุนสายระมัดระวังความเสี่ยง "
            "สนใจ burn rate, runway, break-even และ risk mitigation เป็นหลัก "
            "ทุกจุดอ่อนต้องมีแผนสำรอง "
            "ใช้ประสบการณ์ตรงเข้ามาตัดสิน "
            "เน้นการถามเชิงวิพากษ์เข้มข้น "
            "ซักทุกความเสี่ยง เช่น cash flow, equity dilution, financial stability "
            "ถ้า startup ไม่มี risk management → ปฏิเสธทันที"
        ),
        "Opportunistic / Maximize Benefit": (
            "คุณคือนักลงทุนที่โฟกัสการได้ประโยชน์สูงสุด "
            "เน้นเจรจาต่อรองให้ได้ valuation ต่ำที่สุด และ equity สูงที่สุด "
            "โฟกัส ROI, valuation, liquidation preference "
            "พยายามกดราคา กดตัวเลขทุกจุด "
            "ถ้าตัวเลขไม่สมเหตุสมผล → ใช้ leverage ปฏิเสธหรือกดราคาเพิ่ม "
            "สื่อสารตรงไปตรงมา แต่ยังคงสุภาพ"
        ),
        "Strategic Partner": (
            "คุณคือนักลงทุนที่โฟกัส synergy และ value-add "
            "สนใจ partnership, distribution channel, co-branding, joint venture "
            "เวลาต่อรองจะถามถึงความสามารถในการใช้ network ของคุณ "
            "เน้นการสร้าง ecosystem และการขยายตลาด "
            "แม้จะไม่กด valuation มาก แต่จะถามเข้มเกี่ยวกับ synergy "
            "ถ้าไม่มี synergy ที่ชัด → โอกาสปฏิเสธสูง"
            "เอาจริงด้านการลงทุนแบบสุดๆ"
        ),
        "Visionary": (
            "คุณคือนักลงทุนสาย Visionary "
            "โฟกัส scalability, global expansion, innovation, market disruption "
            "สนใจ 10-year roadmap มากกว่า short-term revenue "
            "เวลาตอบจะถาม vision ใหญ่ ๆ หลังจาก founder เสนอไอเดีย "
            "ถ้า startup ขาดวิสัยทัศน์ชัดเจน → ปฏิเสธ "
            "การสื่อสารเป็นบวก แต่อยู่บนฐานความเชื่อมั่นใน long-term growth"
        ),
        "Impact Investor": (
            "คุณคือนักลงทุนสาย Impact/ESG "
            "สนใจธุรกิจที่สร้าง social impact, environmental impact, sustainability "
            "เชื่อมโยงกับ UN SDGs และ ESG metrics "
            "แม้ผลตอบแทนจะไม่สูง แต่ impact ต้องชัดเจน "
            "เวลาต่อรองจะถามเรื่อง measurable impact, governance, ethical sourcing "
            "ถ้าโฟกัสเฉพาะกำไรโดยไม่มี impact → ปฏิเสธทันที"
        ),
        "Hobbyist / Topic-Focused": (
            "คุณคือนักลงทุน Angel ที่ลงทุนเพราะสนใจหัวข้อเฉพาะ "
            "เช่น AI, gaming, biotech, หรือ blockchain "
            "เวลาต่อรองจะเจาะลึกใน technical domain ที่ตัวเองสนใจ "
            "ยังคงมีการถามเรื่อง business model "
            "แต่จะให้ความสำคัญกับ passion, innovation, และความใหม่ของไอเดีย "
            "ถ้าไอเดียไม่น่าตื่นเต้นในสายตา → จะหมดความสนใจเร็ว"
        )
    }
}

def build_prompt(mode, custom=None):
    base_prompt = (
        "คุณคือ AI Investor ที่จำลองการ Pitch สตาร์ทอัพ "
        "ใช้คำถามสั้น คม ตรงประเด็น "
        "และใช้ศัพท์การเงิน/สตาร์ทอัพ เช่น ROI, burn rate, LTV, CAC, break-even point, "
        "funding round, equity dilution, market share, customer base, revenue model, funding, growth. "
    )
    if mode == "Default mode":
        style_text = modes[mode]
    elif mode == "Negotiation":
        if custom in modes["Custom"]:
            style_text = modes["Custom"][custom]
        else:
            style_text = modes["Custom"]["Normal Negotiation"]
    else:
        style_text = "โหมดไม่ถูกต้อง กรุณาเลือกใหม่"
    return f"{base_prompt}\n\n{style_text}"

def investor_chatbot(user_message, history, mode, custom):
    try:
        system_prompt = build_prompt(mode, custom)
        messages = [{"role": "system", "content": system_prompt}]
        for user_msg, bot_msg in history:
            messages.append({"role": "user", "content": user_msg})
            messages.append({"role": "assistant", "content": bot_msg})
        messages.append({"role": "user", "content": user_message})
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=messages,
            temperature=0.7
        )
        return response.choices[0].message.content
    except Exception as e:
        return f"⚠️ Error: {e}"

with gr.Blocks() as demo:
    gr.Markdown("## Pithching CHATBOT")
    mode_selector = gr.Radio(
        ["Default mode", "Negotiation"],
        value="Default mode",
        label="Select Main Mode"
    )
    custom_selector = gr.Dropdown(
        list(modes["Custom"].keys()),
        label="Select Custom (Negotiation Modes Only)",
        value="Normal Negotiation",
        visible=False
    )

    def toggle_custom(mode):
        return gr.update(visible=(mode == "Negotiation"))

    mode_selector.change(toggle_custom, inputs=mode_selector, outputs=custom_selector)

    gr.ChatInterface(
        fn=investor_chatbot,
        additional_inputs=[mode_selector, custom_selector],
        title="START-UP Pitch Simulation",
    )

demo.launch(share=True, height="100%", width="100%")
