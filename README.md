<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover, user-scalable=yes">
    <title>Simulador Recibo Argentina | Mobile + Rotación</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            -webkit-tap-highlight-color: transparent;
        }
        body {
            background: #eef2f8;
            font-family: 'Segoe UI', 'Roboto', system-ui, -apple-system, 'Helvetica Neue', sans-serif;
            padding: 12px;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }
        /* contenedor principal con respuesta a rotación */
        .app-wrapper {
            width: 100%;
            max-width: 1300px;
            margin: 0 auto;
            transition: all 0.2s ease;
        }
        .sim-card {
            background: white;
            border-radius: 36px;
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
            overflow: hidden;
            padding: 20px 18px 28px;
        }
        h1 {
            font-size: 1.65rem;
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            flex-wrap: wrap;
            gap: 8px;
            color: #0a4b6e;
            margin-bottom: 6px;
        }
        .badge-vigencia {
            font-size: 0.7rem;
            background: #d9eaf5;
            padding: 4px 12px;
            border-radius: 50px;
            font-weight: normal;
            color: #005f8c;
        }
        .subhead {
            border-left: 4px solid #f9b43a;
            padding-left: 14px;
            margin: 8px 0 20px 0;
            color: #2c4c6e;
            font-weight: 500;
            font-size: 0.85rem;
        }
        /* Layout flexible: en mobile vertical column, en horizontal row */
        .dashboard {
            display: flex;
            flex-direction: column;
            gap: 24px;
        }
        /* cuando la pantalla es horizontal o width > 800px, se ponen en fila */
        @media (orientation: landscape) and (min-width: 700px) {
            .dashboard {
                flex-direction: row;
                align-items: stretch;
            }
            .recibo-col {
                flex: 2;
            }
            .grafico-col {
                flex: 1.2;
            }
        }
        @media (min-width: 900px) and (orientation: landscape) {
            .dashboard {
                flex-direction: row;
            }
        }
        /* tarjetas internas */
        .recibo-col, .grafico-col {
            background: #ffffff;
            border-radius: 28px;
            border: 1px solid #e2e9f2;
            padding: 18px;
            transition: all 0.2s;
            box-shadow: 0 2px 8px rgba(0,0,0,0.02);
        }
        .empresa-tag {
            border-bottom: 2px solid #1e6f9f;
            padding-bottom: 12px;
            margin-bottom: 16px;
        }
        .empresa-tag h3 {
            font-size: 1.3rem;
            color: #155f8a;
        }
        .empresa-tag p {
            font-size: 0.7rem;
            color: #4a6f8f;
        }
        /* grid de campos */
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
            gap: 12px;
            background: #f6faff;
            padding: 14px 12px;
            border-radius: 28px;
            margin: 14px 0 20px 0;
        }
        .campo {
            display: flex;
            flex-direction: column;
            gap: 5px;
        }
        .campo label {
            font-size: 0.65rem;
            font-weight: 800;
            letter-spacing: 0.3px;
            color: #2c6285;
            text-transform: uppercase;
        }
        .campo input, .campo select {
            background: white;
            border: 1px solid #cbdbe2;
            border-radius: 24px;
            padding: 8px 12px;
            font-size: 0.85rem;
            font-weight: 500;
            transition: 0.2s;
            width: 100%;
        }
        .campo input:focus {
            border-color: #2c7da0;
            outline: none;
            box-shadow: 0 0 0 2px rgba(44,125,160,0.2);
        }
        /* tablas compactas */
        .table-mini {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.72rem;
            margin: 12px 0;
        }
        .table-mini th, .table-mini td {
            border: 1px solid #e0e8f0;
            padding: 8px 6px;
            text-align: left;
        }
        .table-mini th {
            background: #eef2fa;
            color: #1b4f6e;
        }
        .total-employer-badge {
            background: #eef3fc;
            border-radius: 20px;
            padding: 8px 12px;
            font-weight: bold;
            margin: 10px 0;
            text-align: center;
        }
        .neto-card {
            background: linear-gradient(135deg, #cde5f5, #e1f0fe);
            border-radius: 32px;
            padding: 14px;
            text-align: center;
            margin: 12px 0;
        }
        .neto-card span {
            font-size: 1.8rem;
            font-weight: 800;
            color: #045c8a;
        }
        .flex-stats {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            justify-content: space-between;
            margin: 12px 0;
        }
        .stat-card {
            background: #f8fafd;
            border-radius: 20px;
            padding: 6px 12px;
            flex: 1;
            min-width: 100px;
            text-align: center;
            font-size: 0.7rem;
            font-weight: 500;
        }
        button {
            background: #2c7da0;
            border: none;
            padding: 12px 18px;
            border-radius: 40px;
            color: white;
            font-weight: bold;
            font-size: 0.85rem;
            width: 100%;
            cursor: pointer;
            transition: 0.2s;
            margin-top: 12px;
        }
        button:active {
            transform: scale(0.97);
            background: #1f5f7e;
        }
        .chart-container {
            max-height: 260px;
            margin: 15px 0;
            display: flex;
            justify-content: center;
        }
        .nota-pie {
            font-size: 0.6rem;
            text-align: center;
            color: #5c7e9c;
        }
        hr {
            margin: 14px 0;
            border: 0;
            border-top: 1px solid #e0eaf2;
        }
        @media (max-width: 500px) {
            .sim-card {
                padding: 14px;
            }
            .form-grid {
                grid-template-columns: 1fr 1fr;
                gap: 10px;
            }
            .neto-card span {
                font-size: 1.4rem;
            }
        }
    </style>
</head>
<body>

<div class="app-wrapper">
    <div class="sim-card">
        <h1>Recibo de Sueldo <span class="badge-vigencia">Argentina 2026 | INN</span></h1>
        <div class="subhead">
            Simulador interactivo: cargá valores, descuentos legales + gráfico de torta dinámico (aportes empleador/trabajador)
        </div>
        
        <div class="dashboard">
            <div class="recibo-col">
                <div class="empresa-tag">
                    <h3>EMPRESA MODELO S.A.</h3>
                    <p>C.U.I.T. 30-12345678-9 | Provincia Bs As | Lugar de pago: CABA | F.Pago Aportes: 10/06/2026</p>
                </div>
                
                <div class="form-grid">
                    <div class="campo">
                        <label>Apellido y Nombre</label>
                        <input type="text" id="nombreEmpleado" value="GONZALEZ, MARIA">
                    </div>
                    <div class="campo">
                        <label>N° Legajo</label>
                        <input type="text" id="legajo" value="1245">
                    </div>
                    <div class="campo">
                        <label>C.U.I.L.</label>
                        <input type="text" id="cuil" value="27-12345678-9">
                    </div>
                    <div class="campo">
                        <label>Fecha Ingreso</label>
                        <input type="text" id="fechaIngreso" value="10/03/2019">
                    </div>
                    <div class="campo">
                        <label>Categoría</label>
                        <input type="text" id="categoria" value="Administrativo A">
                    </div>
                    <div class="campo">
                        <label>Sueldo Bruto ($)</label>
                        <input type="number" id="sueldoBruto" value="450000" step="1000">
                    </div>
                    <div class="campo">
                        <label>Antigüedad (%)</label>
                        <input type="number" id="antiguedadPorc" value="5" step="0.5">
                    </div>
                </div>
                
                <table class="table-mini">
                    <thead>
                        <tr><th colspan="3">COSTO TOTAL EMPLEADOR</th></tr>
                        <tr><th>CONCEPTO</th><th>UNIDAD</th><th>MONTO ($)</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>ART</td><td>3%</td><td id="artMonto">0,00</td></tr>
                        <tr><td>Contribución Jubilación (SIPA)</td><td>18%</td><td id="jubEmpleador">0,00</td></tr>
                        <tr><td>Contribución OO.SS.</td><td>6%</td><td id="osEmpleador">0,00</td></tr>
                        <tr><td>Seguro de vida fijo</td><td>Fijo</td><td id="seguroVida">2.500,00</td></tr>
                        <tr><td>CCT Concepto 1 (Sindical empleador)</td><td>1,00%</td><td id="cctEmpleador">0,00</td></tr>
                    </tbody>
                </table>
                
                <div class="total-employer-badge">
                    SUB TOTAL CONTRIBUCIONES EMPLEADOR: <strong id="subtotalEmpleador">$ 0,00</strong>
                </div>
                
                <table class="table-mini">
                    <thead>
                        <tr><th colspan="3">DESCUENTOS AL TRABAJADOR</th></tr>
                        <tr><th>CONCEPTO</th><th>UNIDAD</th><th>MONTO ($)</th></tr>
                    </thead>
                    <tbody>
                        <tr><td>Aporte Jubilación</td><td>11%</td><td id="aporteJub">0,00</td></tr>
                        <tr><td>Ley 19.032</td><td>3%</td><td id="ley19032">0,00</td></tr>
                        <tr><td>Obra Social</td><td>3%</td><td id="descuentoOS">0,00</td></tr>
                        <tr><td>Sindicato / Otros</td><td>1%</td><td id="sindicalTrab">0,00</td></tr>
                    </tbody>
                </table>
                
                <div style="display: flex; justify-content: space-between; background:#f2f6fc; border-radius: 28px; padding: 8px 14px; margin: 12px 0; font-size:0.75rem; flex-wrap: wrap; gap: 4px;">
                    <span> Remunerativo: <strong id="remunerativo">$0</strong></span>
                    <span> No Remunerativo: <strong id="noRemunerativo">$0</strong></span>
                    <span> Descuentos: <strong id="totalDescuentos">$0</strong></span>
                </div>
                
                <div class="neto-card">
                    SUELDO NETO: <span id="sueldoNeto">$ 0,00</span>
                </div>
                
                <div class="flex-stats">
                    <div class="stat-card"><strong>Costo Sindical</strong><br>Empleador: <span id="costoSindicalEmp">$0</span><br>Trabajador: <span id="costoSindicalTrab">$0</span></div>
                    <div class="stat-card"><strong>INSSJP (PAMI)</strong><br>Empleador: <span id="costoPAMI">$0</span></div>
                    <div class="stat-card"><strong>ART</strong><br>Total: <span id="costoArtTotal">$0</span></div>
                </div>
                
                <div class="nota-pie" style="margin-top: 8px;">* Base: Sueldo Bruto + Antigüedad. Empleador: Jub (18%)+OS(6%)+ART(3%)+CCT(1%)+Seguro fijo.</div>
            </div>
            
            <div class="grafico-col">
                <h3 style="text-align:center; margin: 0 0 8px 0;">Composición de Costos</h3>
                <p style="font-size:0.7rem; text-align:center; margin-bottom: 6px;">Aportes Empleador + Trabajador + Sueldo Neto</p>
                
                <div class="chart-container">
                    <canvas id="tortaCostosCanvas" width="400" height="400" style="max-width: 100%; height:auto;"></canvas>
                </div>
                
                <div style="background: #eef3fc; border-radius: 28px; padding: 14px; margin: 12px 0;">
                    <div style="font-weight: bold; font-size:0.9rem;">COSTO TOTAL EMPLEADOR</div>
                    <div style="font-size: 1.8rem; font-weight: 800; color:#0c6b8f;" id="costoTotalEmpleadorSpan">$ 0,00</div>
                    <div style="font-size:0.65rem;">Sueldo Bruto + Antigüedad + Contribuciones + ART + Seguro + CCT</div>
                </div>
                
                <div class="flex-stats">
                    <div class="stat-card"><strong>Sueldo Neto</strong><br><span id="netoMini">$0</span></div>
                    <div class="stat-card"><strong>Seguridad Social (Empl)</strong><br><span id="segSocialMini">$0</span></div>
                    <div class="stat-card"><strong>Aportes Trabajador</strong><br><span id="aportesTrabMini">$0</span></div>
                </div>
                
                <hr>
                <button id="resetBtn">Restablecer valores de ejemplo</button>
                
                <div class="nota-pie" style="margin-top: 12px;">
                    Gira la pantalla: diseño adaptable a horizontal/vertical. Gráfico actualiza en tiempo real.
                </div>
            </div>
        </div>
    </div>
</div>

<script>
    // Elementos DOM
    const sueldoBrutoInput = document.getElementById('sueldoBruto');
    const antiguedadInput = document.getElementById('antiguedadPorc');

    // Tabla empleador
    const artMontoSpan = document.getElementById('artMonto');
    const jubEmpleadorSpan = document.getElementById('jubEmpleador');
    const osEmpleadorSpan = document.getElementById('osEmpleador');
    const seguroVidaSpan = document.getElementById('seguroVida');
    const cctEmpleadorSpan = document.getElementById('cctEmpleador');
    const subtotalEmpleadorSpan = document.getElementById('subtotalEmpleador');

    // Descuentos trabajador
    const aporteJubSpan = document.getElementById('aporteJub');
    const ley19032Span = document.getElementById('ley19032');
    const descuentoOSSpan = document.getElementById('descuentoOS');
    const sindicalTrabSpan = document.getElementById('sindicalTrab');

    // Composición
    const remunerativoSpan = document.getElementById('remunerativo');
    const noRemunerativoSpan = document.getElementById('noRemunerativo');
    const totalDescuentosSpan = document.getElementById('totalDescuentos');
    const sueldoNetoSpans = document.querySelectorAll('#sueldoNeto, #netoMini');

    // Costos extra
    const costoSindicalEmpSpan = document.getElementById('costoSindicalEmp');
    const costoSindicalTrabSpan = document.getElementById('costoSindicalTrab');
    const costoPAMISpan = document.getElementById('costoPAMI');
    const costoArtTotalSpan = document.getElementById('costoArtTotal');
    const costoTotalEmpleadorSpan = document.getElementById('costoTotalEmpleadorSpan');

    const segSocialMini = document.getElementById('segSocialMini');
    const aportesTrabMini = document.getElementById('aportesTrabMini');

    const SEGURO_FIJO = 2500;
    let chartTorta = null;

    function actualizarTodo() {
        // leer sueldo base
        let bruto = parseFloat(sueldoBrutoInput.value);
        if (isNaN(bruto)) bruto = 0;

        let antPorc = parseFloat(antiguedadInput.value);
        if (isNaN(antPorc)) antPorc = 0;

        // cálculo remunerativo
        const antiguedadMonto = bruto * (antPorc / 100);
        const totalRemunerativo = bruto + antiguedadMonto;
        const noRemunerativo = 0;
        const baseCalculo = totalRemunerativo;

        // --- EMPLEADOR ---
        const artMonto = baseCalculo * 0.03;
        const jubEmpleador = baseCalculo * 0.18;
        const osEmpleador = baseCalculo * 0.06;
        const cctEmpleador = baseCalculo * 0.01;
        const seguroVida = SEGURO_FIJO;

        const subtotalEmpleador = artMonto + jubEmpleador + osEmpleador + seguroVida + cctEmpleador;

        // --- TRABAJADOR (descuentos)
        const aporteJub = baseCalculo * 0.11;
        const ley19032 = baseCalculo * 0.03;
        const descuentoOS = baseCalculo * 0.03;
        const sindicalTrab = baseCalculo * 0.01;

        const totalDescuentos = aporteJub + ley19032 + descuentoOS + sindicalTrab;
        const sueldoNeto = totalRemunerativo + noRemunerativo - totalDescuentos;

        // Actualización de textos
        remunerativoSpan.innerText = `$${totalRemunerativo.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        noRemunerativoSpan.innerText = `$${noRemunerativo.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        totalDescuentosSpan.innerText = `$${totalDescuentos.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        
        sueldoNetoSpans.forEach(span => {
            span.innerText = `$${sueldoNeto.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        });

        // Llenar tabla empleador
        artMontoSpan.innerText = artMonto.toLocaleString('es-AR', {minimumFractionDigits:2});
        jubEmpleadorSpan.innerText = jubEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2});
        osEmpleadorSpan.innerText = osEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2});
        seguroVidaSpan.innerText = seguroVida.toLocaleString('es-AR', {minimumFractionDigits:2});
        cctEmpleadorSpan.innerText = cctEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2});
        subtotalEmpleadorSpan.innerText = `$${subtotalEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2})}`;

        // Tabla descuentos
        aporteJubSpan.innerText = aporteJub.toLocaleString('es-AR', {minimumFractionDigits:2});
        ley19032Span.innerText = ley19032.toLocaleString('es-AR', {minimumFractionDigits:2});
        descuentoOSSpan.innerText = descuentoOS.toLocaleString('es-AR', {minimumFractionDigits:2});
        sindicalTrabSpan.innerText = sindicalTrab.toLocaleString('es-AR', {minimumFractionDigits:2});

        // Costos extras
        costoSindicalEmpSpan.innerText = `$${cctEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        costoSindicalTrabSpan.innerText = `$${sindicalTrab.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        costoPAMISpan.innerText = `$${osEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        costoArtTotalSpan.innerText = `$${artMonto.toLocaleString('es-AR', {minimumFractionDigits:2})}`;

        // Costo total empleador
        const costoTotalEmpleador = totalRemunerativo + subtotalEmpleador;
        costoTotalEmpleadorSpan.innerText = `$${costoTotalEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        
        segSocialMini.innerText = `$${subtotalEmpleador.toLocaleString('es-AR', {minimumFractionDigits:2})}`;
        aportesTrabMini.innerText = `$${totalDescuentos.toLocaleString('es-AR', {minimumFractionDigits:2})}`;

        // --- GRÁFICO DE TORTA ---
        const totalAportesEmpleador = subtotalEmpleador;
        const totalAportesTrabajador = totalDescuentos;
        const netoValue = sueldoNeto;

        const labels = ["🏢 Aportes Empleador", "📉 Aportes Trabajador", "💵 Sueldo Neto"];
        const valores = [totalAportesEmpleador, totalAportesTrabajador, netoValue];
        const colores = ["#3b82b6", "#ef4444", "#10b981"];

        const ctx = document.getElementById('tortaCostosCanvas').getContext('2d');

        if (chartTorta) {
            chartTorta.data.datasets[0].data = valores;
            chartTorta.update();
        } else {
            chartTorta = new Chart(ctx, {
                type: 'pie',
                data: {
                    labels: labels,
                    datasets: [{
                        data: valores,
                        backgroundColor: colores,
                        borderWidth: 2,
                        borderColor: 'white'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: true,
                    plugins: {
                        legend: { position: 'bottom', labels: { font: { size: 11 } } },
                        tooltip: { 
                            callbacks: { 
                                label: (context) => `${context.label}: $${context.raw.toLocaleString('es-AR', {minimumFractionDigits: 2})}` 
                            } 
                        }
                    }
                }
            });
        }
    }

    function resetearValores() {
        sueldoBrutoInput.value = "450000";
        antiguedadInput.value = "5";
        document.getElementById('nombreEmpleado').value = "GONZALEZ, MARIA";
        document.getElementById('legajo').value = "1245";
        document.getElementById('cuil').value = "27-12345678-9";
        document.getElementById('fechaIngreso').value = "10/03/2019";
        document.getElementById('categoria').value = "Administrativo A";
        actualizarTodo();
    }

    // Eventos
    sueldoBrutoInput.addEventListener('input', actualizarTodo);
    antiguedadInput.addEventListener('input', actualizarTodo);
    document.getElementById('resetBtn').addEventListener('click', resetearValores);

    const esteticos = ['nombreEmpleado', 'legajo', 'cuil', 'fechaIngreso', 'categoria'];
    esteticos.forEach(id => {
        const el = document.getElementById(id);
        if (el) el.addEventListener('change', () => {});
    });

    window.addEventListener('resize', () => {
        if (chartTorta) {
            setTimeout(() => {
                chartTorta.resize();
                chartTorta.update();
            }, 120);
        }
    });

    window.addEventListener('orientationchange', () => {
        setTimeout(() => {
            if (chartTorta) {
                chartTorta.resize();
                chartTorta.update();
            }
        }, 100);
    });

    // Inicializar al cargar
    actualizarTodo();
</script>
</body>
</html>
