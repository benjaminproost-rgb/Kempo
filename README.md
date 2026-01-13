# Kempo
Kempo 1
import streamlit as st

# --- CONFIGURATIE ---
st.set_page_config(page_title="Kempo Configurator", page_icon="🏠")

# --- DATA ---
PRICES = {
    "M4": 15500, 
    "M6": 21500,
    "steen_optie": 7500,
    "verdieping_optie": 15000,
    "marge": 1.35
}

# --- UI ---
st.title("🏠 Kempo Modulaire Bouw")
st.subheader("Configureer uw Casco+ woning in de Kempen")

with st.sidebar:
    st.header("Uw Modules")
    m4 = st.number_input("Modules 3x4m (bijv. slaapkamer)", 0, 10, 3)
    m6 = st.number_input("Modules 3x6m (bijv. living)", 0, 10, 5)
    
    st.header("Opties")
    gevel = st.selectbox("Gevelafwerking", ["Hout", "Steenstrips"])
    verdieping = st.checkbox("Extra Verdieping")

# --- BEREKENING ---
opp = (m4 * 12) + (m6 * 18)
kost = (m4 * PRICES["M4"]) + (m6 * PRICES["M6"])
if gevel == "Steenstrips": kost += PRICES["steen_optie"]
if verdieping: kost += PRICES["verdieping_optie"]

totaal = kost * PRICES["marge"]

# --- RESULTAAT ---
col1, col2 = st.columns(2)
with col1:
    st.metric("Oppervlakte", f"{opp} m²")
with col2:
    st.metric("Verkoopprijs", f"€ {totaal:,.2f}")

st.info(f"Configuratie: {m4}x M4 en {m6}x M6 modules. Afwerking: {gevel}.")

if st.button("Download Offerte Aanvraag"):
    st.balloons()
    st.success("Uw aanvraag wordt verwerkt!")
