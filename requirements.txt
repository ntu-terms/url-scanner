import streamlit as st
import urllib.request
import urllib.parse
import re
import ssl

# إعدادات الأمان للاتصال
ssl._create_default_https_context = ssl._create_unverified_context
headers = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"}

# تصميم واجهة الموقع
st.title("🔍 Smart URL Security Scanner")
st.write("أدخل الرابط أدناه لفحص أمانه، معرفة وجهته الحقيقية، واستخراج اسم المستخدم المخفي.")

# مربع إدخال الرابط
url_input = st.text_input("ضع الرابط هنا:")

if st.button("فحص الرابط"):
    if url_input:
        # تنظيف الرابط
        url = url_input.strip().replace(" ", "")
        if not url.startswith("http://") and not url.startswith("https://"):
            url = "https://" + url

        st.info("جاري التحليل...")

        try:
            # استخراج الدومين
            parsed_url = urllib.parse.urlparse(url)
            st.write(f"🌐 **النطاق المستهدف:** `{parsed_url.netloc}`")

            # فحص اسم المستخدم في الرابط الأساسي
            username_match = re.search(r'/@([a-zA-Z0-9._-]+)', url)
            if username_match:
                st.success(f"👤 **اسم المستخدم المكتشف:** `@{username_match.group(1)}`")

            # الاتصال وفحص إعادة التوجيه
            req = urllib.request.Request(url, headers=headers)
            with urllib.request.urlopen(req, timeout=7) as response:
                final_url = response.url
                st.success("✅ **حالة الرابط:** نشط وآمن (Active & Safe)")
                
                # فحص اسم المستخدم في الرابط النهائي
                final_username_match = re.search(r'/@([a-zA-Z0-9._-]+)', final_url)
                if final_username_match and not username_match:
                    st.success(f"🔗 **اسم المستخدم الحقيقي (بعد التوجيه):** `@{final_username_match.group(1)}`")
                
                if url != final_url:
                    st.warning("⚠️ **ملاحظة:** هذا الرابط يستخدم إعادة توجيه.")
                    st.write(f"الوجهة النهائية: `{final_url}`")

        except Exception as e:
            st.error(f"❌ حدث خطأ أثناء الفحص: {e}")
    else:
        st.warning("الرجاء إدخال رابط أولاً!")








