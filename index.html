<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Control de Entrega Final - Grupo 502</title>
    <style>
        body { font-family: system-ui, sans-serif; background: #f1f5f9; color: #0f172a; margin: 0; padding: 15px; }
        .box { max-width: 720px; margin: auto; background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 3px 10px rgba(0,0,0,0.08); }
        h2 { margin-top: 0; color: #0f172a; border-bottom: 2px solid #e2e8f0; padding-bottom: 8px; }
        .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 12px; }
        @media (max-width: 560px) { .grid { grid-template-columns: 1fr; } }
        label { display: block; font-size: 12px; font-weight: bold; margin-bottom: 4px; color: #475569; }
        input { width: 100%; padding: 8px; border: 1px solid #cbd5e1; border-radius: 5px; box-sizing: border-box; font-size: 13px; }
        .checks { background: #f8fafc; border: 1px solid #e2e8f0; padding: 12px; border-radius: 6px; margin-bottom: 12px; font-size: 13px; }
        .checks label { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; cursor: pointer; font-weight: normal; color: #1e293b; }
        .checks label:last-child { margin-bottom: 0; }
        .checks input[type="checkbox"] { width: auto; margin: 0; }
        button { width: 100%; padding: 10px; background: #0284c7; color: #fff; border: none; border-radius: 5px; font-weight: bold; cursor: pointer; font-size: 13px; }
        button:hover { background: #0369a1; }
        .item { border: 1px solid #e2e8f0; border-left: 5px solid #16a34a; padding: 10px 12px; border-radius: 6px; margin-top: 10px; background: #fff; display: flex; justify-content: space-between; align-items: center; }
        .item.incompleto { border-left-color: #d97706; }
    </style>
</head>
<body>
<div class="box">
    <h2>✅ Verificador de Entrega Final — Grupo 502</h2>

    <div class="grid">
        <div>
            <label>Nombre del Proyecto:</label>
            <input type="text" id="proy" placeholder="Ej. TaskMaster Pro, EcoMarket...">
        </div>
        <div>
            <label>Integrantes (Pareja / Individual):</label>
            <input type="text" id="alumnos" placeholder="Ej. Alumno A y Alumno B">
        </div>
    </div>

    <div class="checks">
        <label><input type="checkbox" id="c1"> Sin errores de sintaxis ni fallos en consola (F12).</label>
        <label><input type="checkbox" id="c2"> Datos guardados y recuperados correctamente en localStorage.</label>
        <label><input type="checkbox" id="c3"> Código respaldado y listo para revisión / exposición.</label>
    </div>

    <button onclick="guardarRevision()">Registrar Estado de Entrega</button>
    <div id="listaEntregas"></div>
</div>

<script>
    function getEntregas() { return JSON.parse(localStorage.getItem("cierre_502_nov30")) || []; }
    function setEntregas(d) { localStorage.setItem("cierre_502_nov30", JSON.stringify(d)); }

    function guardarRevision() {
        const proy = document.getElementById("proy").value.trim();
        const alumnos = document.getElementById("alumnos").value.trim();
        const ok1 = document.getElementById("c1").checked;
        const ok2 = document.getElementById("c2").checked;
        const ok3 = document.getElementById("c3").checked;

        if (!proy || !alumnos) {
            alert("⚠️ Ingresa el nombre del proyecto y los integrantes.");
            return;
        }

        const completo = ok1 && ok2 && ok3;
        const estado = completo ? "Entrega Completa" : "Pendiente de Ajuste";

        const lista = getEntregas();
        lista.unshift({ id: Date.now(), proy, alumnos, estado, completo });
        setEntregas(lista);

        document.getElementById("proy").value = "";
        document.getElementById("alumnos").value = "";
        document.getElementById("c1").checked = false;
        document.getElementById("c2").checked = false;
        document.getElementById("c3").checked = false;
        renderEntregas();
    }

    function borrarEntrega(id) {
        setEntregas(getEntregas().filter(e => e.id !== id));
        renderEntregas();
    }

    function renderEntregas() {
        const lista = getEntregas();
        const box = document.getElementById("listaEntregas");
        box.innerHTML = "";

        lista.forEach(e => {
            box.innerHTML += `
                <div class="item ${e.completo ? '' : 'incompleto'}">
                    <div>
                        <strong>${e.proy}</strong> — <span>${e.alumnos}</span><br>
                        <small>Estatus: <strong>${e.estado}</strong></small>
                    </div>
                    <button onclick="borrarEntrega(${e.id})" style="width:auto; background:#dc2626; padding:5px 9px; font-size:11px;">X</button>
                </div>`;
        });
    }
    renderEntregas();
</script>
</body>
</html>
