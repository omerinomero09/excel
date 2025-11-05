import streamlit as st
import pandas as pd
import plotly.express as px
import os

# --- 1. CONFIGURACIÓN DE LA PÁGINA ---
st.set_page_config(
    page_title="Dashboard de Viáticos OMER",
    page_icon="📊",
    layout="wide"
)

# --- 2. FUNCIÓN PARA CARGAR DATOS (CON CACHÉ) ---
@st.cache_data
def cargar_datos(ruta_archivo):
    """
    Carga los datos desde TODAS las hojas del archivo Excel generado por la Actividad 1
    y las combina en un solo DataFrame, añadiendo la columna 'Status'.
    """
    if not os.path.exists(ruta_archivo):
        st.error(f"Error: No se encontró el archivo '{ruta_archivo}'.")
        st.error("Por favor, ejecuta primero el script de procesamiento (Actividad 1) para generar el reporte.")
        return pd.DataFrame()
    
    try:
        hojas_status = ['Atendidos', 'Pendientes', 'Cancelados', 'No Encontrados']
        dict_dfs = pd.read_excel(ruta_archivo, sheet_name=hojas_status)

        lista_dfs_con_status = []
        
        for status_name, df_hoja in dict_dfs.items():
            if not df_hoja.empty:
                df_hoja['Status'] = status_name
                lista_dfs_con_status.append(df_hoja)
        
        if not lista_dfs_con_status:
            st.warning("El archivo Excel se cargó, pero todas las hojas están vacías.")
            return pd.DataFrame()

        df_completo = pd.concat(lista_dfs_con_status, ignore_index=True)

        # --- ¡SOLUCIÓN PROACTIVA AL ERROR ArrowTypeError! ---
        # Forzamos todas las columnas "problemáticas" a ser de tipo string (str)
        # Esto evita el error de PyArrow con tipos de datos mixtos (int, str, NaN, fechas)
        try:
            # Lista de columnas que causan problemas de tipos mixtos
            columnas_a_convertir = [
                'ODT', 
                'CASO', 
                'BLMID', 
                'FECHA ASIGNACION', 
                'FECHA SOLICITUD VIATICOS', 
                'FECHA CIERRE'
            ]
            
            for col in columnas_a_convertir:
                if col in df_completo.columns:
                    df_completo[col] = df_completo[col].astype(str).fillna('N/A')
                else:
                    st.warning(f"Advertencia: No se encontró la columna '{col}' en los datos cargados.")

        except Exception as e:
            st.error(f"Error crítico al convertir columnas a string: {e}")
            return pd.DataFrame()
        # --- FIN DE LA SOLUCIÓN ---

        if df_completo.empty:
            st.warning("El archivo Excel se cargó, pero parece estar vacío.")
            return pd.DataFrame()
            
        return df_completo
        
    except ValueError as ve:
        st.error(f"Error: No se encontraron las hojas esperadas en el archivo Excel.")
        st.error(f"Asegúrate de que tu archivo '{ruta_archivo}' contenga TODAS estas hojas: {hojas_status}")
        st.error(f"Detalle del error: {ve}")
        return pd.DataFrame()
    except Exception as e:
        st.error(f"Error al leer el archivo Excel: {e}")
        return pd.DataFrame()

# --- 3. TÍTULO Y DESCRIPCIÓN ---
st.title("📊 Dashboard de Seguimiento de Viáticos")
st.markdown("Resultados del cruce de información entre Finanzas y Servicios (OMER)")

# --- 4. CARGA DE DATOS ---
RUTA_REPORTE = 'Reporte_Viaticos_Finanzas - test de Oct.xlsx'  # IMPORTANTE: Este archivo debe estar en la misma carpeta
df = cargar_datos(RUTA_REPORTE)

if df.empty:
    st.warning("No se pudieron cargar datos para mostrar.")
    st.stop() 

# --- 5. FILTROS EN LA BARRA LATERAL (SIDEBAR) ---
st.sidebar.header("Filtros del Reporte")

try:
    lista_status = df['Status'].unique()
    status_seleccionado = st.sidebar.multiselect(
        "Filtrar por Status:",
        options=lista_status,
        default=lista_status
    )

    df_filtrado = df[df['Status'].isin(status_seleccionado)]

except Exception as e:
    st.error(f"Error inesperado al procesar la columna 'Status': {e}")
    st.stop()

# --- 6. MOSTRAR KPIs (Métricas Principales) ---
st.header("Métricas Clave (Resultados Totales)")

try:
    total_solicitudes = len(df)
    num_atendidas = df[df['Status'] == 'Atendidos'].shape[0]
    num_pendientes = df[df['Status'] == 'Pendientes'].shape[0]
    num_cancelados = df[df['Status'] == 'Cancelados'].shape[0]
    num_no_encontrados = df[df['Status'] == 'No Encontrados'].shape[0]

    col1, col2, col3, col4, col5 = st.columns(5)
    with col1:
        st.metric(label="Total Solicitudes", value=total_solicitudes)
    with col2:
        st.metric(label="Atendidas", value=num_atendidas)
    with col3:
        st.metric(label="Pendientes", value=num_pendientes)
    with col4:
        st.metric(label="Cancelados", value=num_cancelados)
    with col5:
        st.metric(label="No Encontrados", value=num_no_encontrados, delta=f"{num_no_encontrados} (Revisar)", delta_color="inverse")
except KeyError:
    st.error("Error al calcular KPIs. Asegúrate de que las hojas 'Atendidos', 'Pendientes', etc., existan.")
except Exception as e:
    st.error(f"Error al mostrar KPIs: {e}")


# --- 7. MOSTRAR GRÁFICOS (con el DataFrame FILTRADO) ---
st.header(f"Visualización de Datos ({len(df_filtrado)} resultados)")

if df_filtrado.empty:
    st.warning("No hay datos para mostrar con los filtros seleccionados.")
else:
    try:
        df_conteo_status = df_filtrado['Status'].value_counts().reset_index()
        df_conteo_status.columns = ['Status', 'Cantidad'] # Renombramos columnas

        col_graf_1, col_graf_2 = st.columns(2)

        with col_graf_1:
            st.subheader("Distribución por Status (Barras)")
            fig_barras = px.bar(
                df_conteo_status,
                x='Status',
                y='Cantidad',
                title='Conteo de Solicitudes por Status',
                color='Status',
                text='Cantidad'
            )
            st.plotly_chart(fig_barras, use_container_width=True)

        with col_graf_2:
            st.subheader("Distribución por Status (Pastel)")
            fig_pie = px.pie(
                df_conteo_status,
                names='Status',
                values='Cantidad',
                title='Proporción de Solicitudes por Status',
                hole=0.3
            )
            st.plotly_chart(fig_pie, use_container_width=True)
            
    except Exception as e:
        st.error(f"Error al generar los gráficos: {e}")


# --- 8. MOSTRAR TABLA DE DATOS (DataFrame) ---
st.header("Detalle de Solicitudes (Filtradas)")
st.dataframe(df_filtrado) 

st.sidebar.info("Este dashboard es el entregable de la Actividad 3.")
