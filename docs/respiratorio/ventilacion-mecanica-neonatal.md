# Ventilación mecánica neonatal

<nav class="protocol-shortcuts" aria-label="Accesos rápidos del protocolo">
  <a href="#asistente">Asistente</a>
  <a href="#eleccion">Elección</a>
  <a href="#objetivos">Objetivos</a>
  <a href="#cpap">CPAP</a>
  <a href="#vni">BiPAP / NIPPV</a>
  <a href="#intubacion">Intubación</a>
  <a href="#invasiva">Servo-i / SLE5000</a>
  <a href="#ajustes">Ajustes</a>
  <a href="#patologia">Patologías</a>
  <a href="#vafo">VAFO</a>
  <a href="#deterioro">Deterioro brusco</a>
  <a href="#extubacion">Extubación</a>
  <a href="#traslado">Traslado</a>
  <a href="#bibliografia">Bibliografía</a>
</nav>

<div class="protocol-intro" markdown="1">

**Ámbito:** soporte respiratorio neonatal tras la estabilización inicial, adaptado a una unidad de nivel IIB. Priorizar el soporte no invasivo, el surfactante precoz cuando esté indicado y la ventilación invasiva sincronizada con volumen objetivo siempre que sea técnicamente fiable.

**Equipos de la unidad:** VIASYS Infant Flow (asumido SiPAP con modalidad BiPhasic, confirmar versión), SLE1000, Servo-i y SLE5000. Los parámetros son de inicio y deben ajustarse a la respuesta clínica, gasometría, mecánica pulmonar y configuración real del equipo.

</div>


<a id="asistente"></a>
## Herramientas de guardia

<div id="neo-vent-tools" class="clinical-card">
  <style>
    #neo-vent-tools .nv-grid {display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%, 12rem),1fr));gap:.6rem .9rem;margin:.5rem 0;}
    #neo-vent-tools label {display:block;font-weight:650;font-size:.82rem;}
    #neo-vent-tools input:not([type=checkbox]),#neo-vent-tools select {display:block;box-sizing:border-box;width:100%;border:1px solid #7996b4;border-radius:6px;padding:.5rem;background:var(--md-default-bg-color);color:var(--md-default-fg-color);font:inherit;}
    #neo-vent-tools button {border:1px solid #174b83;border-radius:6px;background:#174b83;color:white;padding:.5rem .85rem;font:inherit;cursor:pointer;margin:.4rem .3rem .4rem 0;}
    #neo-vent-tools button[type=reset]{background:transparent;color:var(--md-default-fg-color);}
    #neo-vent-tools .nv-result{border-left:3px solid #1769aa;background:var(--md-default-bg-color);padding:.65rem;margin:.5rem 0;overflow-wrap:anywhere;}
    #neo-vent-tools .nv-result.nv-alert{border-color:#b91c1c;}
    #neo-vent-tools dl {display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.5fr);gap:.4rem .65rem;margin:.4rem 0;}
    #neo-vent-tools dt {font-weight:700;} #neo-vent-tools dd{margin:0;}
    #neo-vent-tools details {margin:.8rem 0;} #neo-vent-tools summary{cursor:pointer;font-weight:700;}
    @media print {#neo-vent-tools {display:none!important;}}
  </style>
  <p><strong>Asistente de programación inicial</strong></p>
  <p>Selecciona la modalidad ya indicada clínicamente. Se muestran rangos del protocolo adaptados al equipo, no una prescripción automática. No calcula una PIP ni FiO₂ iniciales a partir del peso.</p>
  <form id="nv-plan">
    <div class="nv-grid">
      <label>Peso (kg)<input id="nv-w" type="text" inputmode="decimal" placeholder="Ej. 2,5" autocomplete="off"></label>
      <label>EG al nacimiento (semanas completas)<input id="nv-eg" type="text" inputmode="numeric" placeholder="Ej. 34" autocomplete="off"></label>
      <label>Respirador<select id="nv-device"><option value="">Seleccionar</option><option value="viasys">VIASYS Infant Flow</option><option value="sle1000">SLE1000</option><option value="servo">Servo-i</option><option value="sle5000">SLE5000</option></select></label>
      <label>Modalidad<select id="nv-mode"><option value="">Selecciona el respirador</option></select></label>
      <label>Patología<select id="nv-path"><option value="">Seleccionar</option><option value="general">Otra / distrés inespecífico</option><option value="sdr">SDR del prematuro</option><option value="extreme">Prematuridad &lt;28 semanas</option><option value="infection">Neumonía / sepsis</option><option value="ehi">Asfixia / EHI</option><option value="leak">Fuga aérea</option><option value="samR">SAM restrictivo</option><option value="samO">SAM obstructivo</option><option value="htpp">HTPP</option><option value="dbp">DBP establecida</option></select></label>
    </div>
    <button type="submit">Ver programación orientativa</button><button type="reset">Limpiar</button>
    <div id="nv-plan-out" class="nv-result" role="status" aria-live="polite">Introduce los datos y selecciona la modalidad.</div>
  </form>
  <details open>
    <summary>Calculadora de volumen corriente</summary>
    <form id="nv-vol">
      <div class="nv-grid">
        <label>Peso (kg)<input id="nv-vw" type="text" inputmode="decimal" placeholder="Ej. 2,5" autocomplete="off"></label>
        <label>Vt elegido (mL/kg)<input id="nv-vt" type="text" inputmode="decimal" placeholder="Ej. 5" autocomplete="off"></label>
      </div>
      <button type="submit">Calcular Vt en mL</button><button type="reset">Limpiar</button>
      <div id="nv-vol-out" class="nv-result" role="status" aria-live="polite">Vt (mL) = peso (kg) × Vt (mL/kg).</div>
      <small>Ventilación convencional exclusivamente. Rango habitual 4–6 mL/kg; objetivos diferentes solo en situaciones seleccionadas. Comprueba precisión y redondeo del equipo.</small>
    </form>
  </details>
  <details>
    <summary>Revisión de gasometría y oxigenación</summary>
    <p>Revisión de alertas y causas corregibles; no sustituye la exploración ni genera órdenes de ajuste. Utilizar PaCO₂ arterial; introducir los objetivos de SpO₂ prescritos para este paciente.</p>
    <form id="nv-gas">
      <label><input id="nv-urgent" type="checkbox"> Deterioro grave, apnea mantenida o ventilación ineficaz</label>
      <div class="nv-grid">
        <label>Soporte actual<select id="nv-gmode"><option value="">Seleccionar</option><option value="vni">VNI (CPAP / BiPhasic)</option><option value="vg">VMC con volumen objetivo</option><option value="pc">VMC sin volumen objetivo</option><option value="hfo">VAFO sin VG</option></select></label>
        <label>pH<input id="nv-ph" type="text" inputmode="decimal" placeholder="Ej. 7,28" autocomplete="off"></label>
        <label>PaCO₂ arterial (mmHg)<input id="nv-co2" type="text" inputmode="decimal" placeholder="Ej. 58" autocomplete="off"></label>
        <label>FiO₂ (%)<input id="nv-fio" type="text" inputmode="decimal" placeholder="Ej. 35 (no 0,35)" autocomplete="off"></label>
        <label>SpO₂ medida (%)<input id="nv-spo" type="text" inputmode="decimal" placeholder="Ej. 92" autocomplete="off"></label>
        <label>SpO₂ objetivo inferior (%)<input id="nv-low" type="text" inputmode="decimal" placeholder="Ej. 90" autocomplete="off"></label>
        <label>SpO₂ objetivo superior (%)<input id="nv-high" type="text" inputmode="decimal" placeholder="Ej. 94" autocomplete="off"></label>
      </div>
      <label><input id="nv-optimized" type="checkbox"> VNI ya optimizada, si procede</label>
      <button type="submit">Revisar parámetros</button><button type="reset">Limpiar</button>
      <div id="nv-gas-out" class="nv-result" role="status" aria-live="polite">Introduce los datos actuales.</div>
    </form>
  </details>
  <p><small>Los datos se procesan en el navegador; no se guardan ni se envían. Herramientas de apoyo pendientes de validación local con los respiradores instalados. En caso de urgencia, no retrasar la intervención por introducir datos.</small></p>
  <noscript>Las herramientas requieren JavaScript. Consultar las tablas del protocolo.</noscript>
</div>

<script>
(function(){
'use strict';

function neoVentPlan(d){
  const n=d.device, m=d.mode, p=d.pathology, w=d.weight, eg=d.eg;
  if(!Number.isFinite(w)||w<0.3||w>7||!Number.isFinite(eg)||eg<22||eg>43) return {error:'Introduce peso de 0,3 a 7 kg y edad gestacional al nacimiento de 22 a 43 semanas.'};
  const allowed={viasys:['cpap','biphasic'],sle1000:['cpap'],servo:['prvc','pc'],sle5000:['ptvvg','ptv','hfo']};
  if(!allowed[n]||!allowed[n].includes(m)||!p) return {error:'Selecciona respirador, modalidad y patología.'};
  const rows=[],notes=[];
  const row=(a,b)=>rows.push([a,b]);
  const fmt=x=>new Intl.NumberFormat('es-ES',{maximumFractionDigits:2}).format(x);
  const span=(a,b)=>fmt(a)+'–'+fmt(b);
  if(eg<32) notes.push('Prematuro <32 semanas: coordinar precozmente con Neonatología de referencia según capacidad de la unidad.');
  if(p==='sdr'&&eg>=37) notes.push('El perfil SDR del prematuro no es aplicable automáticamente al RN a término; revisar diagnóstico.');
  if(p==='extreme'&&eg>=28) return {error:'El perfil de prematuridad extrema corresponde a EG <28 semanas.'};
  if(p==='sdr'&&eg<28) notes.push('También consultar el perfil específico de prematuridad <28 semanas; individualizar.');
  if(['ehi','htpp','leak'].includes(p)) notes.push('Patología de alto riesgo: individualizar objetivos y coordinar asistencia especializada. No aplicar parámetros como pauta automática.');
  if(m==='cpap'||m==='biphasic'){
    if(['leak','ehi','htpp','samO','samR'].includes(p)) notes.push('Confirmar que la VNI es apropiada en esta situación; no utilizar ante respiración ineficaz, agotamiento o neumotórax a tensión. Neumotórax no drenado: contraindicación relativa.');
    if(m==='cpap'){
      row('CPAP inicial','6 cmH₂O; rango '+(['sdr','extreme'].includes(p)?'6–8':'5–7')+' cmH₂O');
      row('Flujo',n==='sle1000'?'Regulación automática en CPAP; verificar presión proximal.':'Ajustar flujo bajo hasta obtener presión medida.');
    }else{
      row('Presión baja','5–6 cmH₂O');row('Presión alta absoluta','8–10 cmH₂O');row('Diferencial','2–4 cmH₂O; elegir combinación compatible');
      row('Frecuencia','10–15 ciclos/min');row('T-High','0,6–1 s');
      notes.push('BiPhasic = CPAP de doble nivel, no NIPPV. Ajustar los flujos para alcanzar ambas presiones medidas.');
    }
    row('FiO₂','Titular al objetivo de SpO₂');row('Interfase','Mascarilla nasal o cánulas cortas; humidificación activa y sonda orogástrica.');
    if(['sdr','extreme'].includes(p)) notes.push('Valorar surfactante precoz: FiO₂ >0,30 con CPAP ≥6 cmH₂O y SDR compatible, o LUS >8 en contexto adecuado.');
    notes.push('Si tras optimización precisa FiO₂ >0,40, PaCO₂ >60 con pH <7,25 o >3 apneas/h con intervención vigorosa, valorar intubación sin demorarla en deterioro grave.');
  }else if(m==='hfo'){
    row('Modalidad','HFO Only; sin VG oscilatorio');
    row('PMA','1–2 cmH₂O sobre PMA previa si pulmón reclutable; igual si fuga aérea. No calcular sin valorar reclutabilidad.');
    row('Frecuencia','8–15 Hz; individualizar según peso y mecánica');
    row('Delta P','20–30 cmH₂O orientativos; titular a oscilación y gasometría');
    row('I:E','1:2 si disponible');row('FiO₂','Inicialmente la previa; titular a SpO₂');
    notes.push('VAFO de rescate por personal entrenado; confirmar indicación, hemodinámica y traslado. No programar Vt convencional en HFO.');
  }else{
    const profiles={
      general:['5–6',4,6,'0,30–0,35','35–40 (respaldo)'],
      sdr:['5–8',5,6,'0,30–0,35','50–55'],
      extreme:['5–6',4,6,'0,30–0,35','40–60'],
      infection:['5–7',4,6,'0,30–0,40','20–40'],
      ehi:['5–6',4,6,'0,35–0,40','20–40'],
      leak:['Mínima eficaz',null,6,'Corto; individualizar','40–55 si constante de tiempo corta'],
      samR:['5–10',5.5,6,'Según curvas','50'],
      samO:['4–5',5,5,'Según curvas; Te prolongado','30'],
      htpp:['5–6',4,6,'Individualizar','Individualizar'],
      dbp:['6–8',6,8,'0,35–0,45','20–40']
    };
    const q=profiles[p];if(!q)return {error:'Selecciona una patología.'};
    row('Modalidad',({prvc:'PRVC',pc:'PC',ptvvg:'PTV + volumen objetivo (según versión)',ptv:'PTV sin volumen objetivo'})[m]);
    row('PEEP',q[0]+(p==='leak'?'':' cmH₂O'));
    const vg=m==='prvc'||m==='ptvvg';
    let vt=q[1]===null?'<6 mL/kg (volumen <'+fmt(6*w)+' mL; no fija objetivo)':(q[1]===q[2]?fmt(q[1])+' mL/kg = '+fmt(q[1]*w)+' mL':span(q[1],q[2])+' mL/kg = '+span(q[1]*w,q[2]*w)+' mL');
    row(vg?'Rango Vt objetivo':'Rango Vt espirado a comprobar',vt);
    row('Ti',q[3]+(/^[0-9]/.test(q[3])?' s':''));
    row('FR orientativa',q[4]+(q[4]==='Individualizar'?'':' rpm'));
    row('FiO₂','Titular a objetivo de SpO₂');
    row('Trigger','Sensible, sin autociclado; ajustar a equipo');
    row(vg?'Límite/alarma de PIP':'Presión inspiratoria','Individualizar; no calculable solo por peso.');
    if(n==='servo') notes.push('Servo-i: confirmar categoría infantil, opciones y rango/precisión del Vt. En PC la presión se expresa SOBRE PEEP. No introducir PIP total como presión sobre PEEP.');
    if(n==='sle5000') notes.push('SLE5000: comprobar sensor, fugas, unidades (mbar o cmH₂O) y opción de volumen objetivo. PIP es presión pico total.');
    if(p==='samO'||p==='dbp')notes.push('Vigilar flujo espiratorio y auto-PEEP; prolongar espiración si atrapamiento.');
    if(p==='ehi')notes.push('Evitar hipocapnia y fluctuaciones de CO₂; considerar corrección por temperatura según protocolo de hipotermia.');
    if(p==='htpp')notes.push('Monitorizar SpO₂ pre/postductal; PaO₂ orientativa 70–100 mmHg según artículo 2026; valorar ecocardiografía.');
    notes.push('FR según modo, esfuerzo espontáneo y curvas; los valores no equivalen siempre a frecuencia de respaldo. Control de Vt, PIP, fugas, hemodinámica y gasometría a los 20–30 min tras estabilización o antes si deterioro.');
  }
  return {rows,notes};
}
function neoVentVolume(w,v){
  if(!Number.isFinite(w)||w<0.3||w>7||!Number.isFinite(v)||v<3||v>8) return null;
  return w*v;
}
function neoVentGas(d){
  const {mode,ph,co2,fio,spo,low,high,urgent,optimized}=d;
  if(urgent)return {urgent:true,items:['Deterioro grave o apnea mantenida: ayuda inmediata, valorar ventilación eficaz y actuar según estabilización/reanimación. En intubado revisar DOPE. No esperar al cálculo.']};
  if(!['vni','vg','pc','hfo'].includes(mode)||!Number.isFinite(ph)||ph<6.5||ph>7.8||!Number.isFinite(co2)||co2<10||co2>150||!Number.isFinite(fio)||fio<21||fio>100||!Number.isFinite(spo)||spo<30||spo>100||!Number.isFinite(low)||!Number.isFinite(high)||low<70||high>100||low>=high)return {error:'Revisa modalidad, pH (6,5–7,8), PaCO₂ arterial (10–150 mmHg), FiO₂ (21–100 %), SpO₂ (30–100 %) y límites del objetivo de SpO₂.'};
  const items=[];
  if(mode==='vni'&&(co2>60&&ph<7.25||fio>40||spo<low))items.push((optimized?'Criterio de fracaso de VNI si persistente: valorar intubación.':'Posible fracaso de VNI: optimizar y reevaluar de inmediato; valorar intubación si persiste. No retrasarla ante deterioro.'));
  if(spo<low)items.push('SpO₂ baja: comprobar señal, vía aérea/interfase, equipo, neumotórax, reclutamiento y hemodinámica; titular FiO₂. Si infrarreclutamiento, valorar CPAP/PEEP/PMA según modalidad.');
  if(spo>high&&fio>21)items.push('SpO₂ por encima del objetivo con oxígeno: valorar descenso de FiO₂ y reevaluar.');
  if(co2>55&&ph<7.25){
    items.push(({vni:'Hipercapnia con acidemia: revisar fugas, permeabilidad, trabajo respiratorio y eficacia del soporte.',vg:'Hipercapnia con acidemia: revisar Vt real, fugas, límite de PIP, tubo y mecánica; valorar ajuste de Vt o FR si espiración suficiente.',pc:'Hipercapnia con acidemia: revisar tubo, Vt espirado y mecánica; valorar ajuste de presión o FR si espiración suficiente.',hfo:'Hipercapnia con acidemia: comprobar tubo, oscilación y reclutamiento; valorar Delta P y, si insuficiente, frecuencia en HFO sin VG.'})[mode]);
  }else if(co2<35){
    items.push(({vni:'Hipocapnia: revisar gasometría, esfuerzo respiratorio y patología; no asumir exceso de soporte.',vg:'Hipocapnia: revisar Vt objetivo/real, FR total y autociclado; reevaluar asistencia.',pc:'Hipocapnia: comprobar Vt y FR total; valorar reducir asistencia si excesiva.',hfo:'Hipocapnia: comprobar gasometría y valorar reducción de Delta P.'})[mode]);
  }else if(co2>55)items.push('PaCO₂ elevada sin acidemia marcada: valorar tendencia, patología y objetivos individuales antes de cambiar soporte.');
  if(ph<7.25&&co2<=55)items.push('Acidemia sin hipercapnia marcada: evaluar componente metabólico, perfusión y causa; no aumentar ventilación automáticamente.');
  if(ph>7.45&&co2>=35)items.push('Alcalemia: valorar componente metabólico y contexto clínico.');
  if(!items.length)items.push('Sin alertas según los umbrales orientativos introducidos; no descarta deterioro clínico ni necesidad de cambios.');
  items.push('Interpretar con tendencia, exploración, curvas, edad y patología. Los umbrales generales no sustituyen objetivos específicos en EHI, HTPP o cardiopatía.');
  return {items};
}
const by=id=>document.getElementById(id);
if(!by('neo-vent-tools'))return;
const val=id=>by(id).value;
const num=id=>{
 const s=val(id).trim().replace(',','.');
 return /^\d+(?:\.\d+)?$/.test(s)?Number(s):NaN;
};
const fmt=x=>new Intl.NumberFormat('es-ES',{maximumFractionDigits:2}).format(x);
const modes={viasys:[['cpap','nCPAP'],['biphasic','BiPhasic']],sle1000:[['cpap','CPAP']],servo:[['prvc','PRVC'],['pc','PC']],sle5000:[['ptvvg','PTV + volumen objetivo'],['ptv','PTV sin volumen objetivo'],['hfo','HFO Only']]};
function updateModes(){
 const el=by('nv-mode');el.replaceChildren();
 const opts=modes[val('nv-device')]||[];
 for(const [v,t] of [['','Seleccionar'],...opts]){
  const o=document.createElement('option');o.value=v;o.textContent=t;el.append(o);
 }
}
function resetOut(id,t,alert=false){
 const el=by(id);el.textContent=t;el.classList.toggle('nv-alert',alert);return el;
}
function list(el,items){
 const ul=document.createElement('ul');for(const t of items){const li=document.createElement('li');li.textContent=t;ul.append(li);}el.append(ul);
}
function invalidate(id,t){resetOut(id,t);}
by('nv-device').addEventListener('change',updateModes);
by('nv-plan').addEventListener('input',()=>invalidate('nv-plan-out','Datos modificados. Pulsa Ver programación orientativa.'));
by('nv-plan').addEventListener('change',()=>invalidate('nv-plan-out','Datos modificados. Pulsa Ver programación orientativa.'));
by('nv-plan').addEventListener('submit',e=>{
 e.preventDefault();
 const eg=num('nv-eg');
 if(!Number.isInteger(eg)){resetOut('nv-plan-out','Introduce semanas completas de gestación.',true);return;}
 const d=neoVentPlan({weight:num('nv-w'),eg,device:val('nv-device'),mode:val('nv-mode'),pathology:val('nv-path')});
 if(d.error){resetOut('nv-plan-out',d.error,true);return;}
 const el=resetOut('nv-plan-out','');
 const title=document.createElement('strong');title.textContent='Programación orientativa · '+fmt(num('nv-w'))+' kg · '+eg+' semanas';el.append(title);
 const dl=document.createElement('dl');
 for(const [a,b] of d.rows){const dt=document.createElement('dt'),dd=document.createElement('dd');dt.textContent=a;dd.textContent=b;dl.append(dt,dd);}
 el.append(dl);list(el,d.notes);
 if(!val('nv-vw'))by('nv-vw').value=val('nv-w');
});
by('nv-vol').addEventListener('input',()=>invalidate('nv-vol-out','Datos modificados. Pulsa Calcular.'));
by('nv-vol').addEventListener('submit',e=>{
 e.preventDefault();const w=num('nv-vw'),v=num('nv-vt'),res=neoVentVolume(w,v);
 if(res===null){resetOut('nv-vol-out','Introduce peso de 0,3–7 kg y Vt elegido de 3–8 mL/kg.',true);return;}
 resetOut('nv-vol-out',fmt(w)+' kg × '+fmt(v)+' mL/kg = '+fmt(res)+' mL.'+(v<4||v>6?' Fuera del rango protector habitual: comprobar indicación específica.':''),v<4||v>6);
});
by('nv-gas').addEventListener('input',()=>{
 if(by('nv-urgent').checked)resetOut('nv-gas-out','Deterioro grave: solicitar ayuda y estabilizar ahora; no esperar al cálculo.',true);
 else invalidate('nv-gas-out','Datos modificados. Pulsa Revisar parámetros.');
});
by('nv-gas').addEventListener('submit',e=>{
 e.preventDefault();
 const d=neoVentGas({mode:val('nv-gmode'),ph:num('nv-ph'),co2:num('nv-co2'),fio:num('nv-fio'),spo:num('nv-spo'),low:num('nv-low'),high:num('nv-high'),urgent:by('nv-urgent').checked,optimized:by('nv-optimized').checked});
 if(d.error){resetOut('nv-gas-out',d.error,true);return;}
 const el=resetOut('nv-gas-out',d.urgent?'Actuación inmediata':'Revisión clínica',d.urgent||d.items.some(t=>t.includes('fracaso')));
 list(el,d.items);
});
for(const [id,out,msg] of [['nv-plan','nv-plan-out','Introduce los datos y selecciona la modalidad.'],['nv-vol','nv-vol-out','Vt (mL) = peso (kg) × Vt (mL/kg).'],['nv-gas','nv-gas-out','Introduce los datos actuales.']]){
 by(id).addEventListener('reset',()=>setTimeout(()=>{if(id==='nv-plan')updateModes();resetOut(out,msg);},0));
}
updateModes();
})();
</script>

<a id="eleccion"></a>
## 1. Elección del soporte

| Situación | Soporte |
|---|---|
| Hipoxemia sin distrés significativo | Oxigenoterapia convencional |
| Distrés leve en RN >28 semanas seleccionado | Alto flujo si disponible; no primera elección en SDR del prematuro |
| Distrés con respiración espontánea eficaz | CPAP (SLE1000 o VIASYS) |
| SDR del prematuro | CPAP; valorar surfactante precoz y NIPPV si disponible |
| CPAP insuficiente con respiración espontánea | Optimizar CPAP; considerar BiPhasic en VIASYS o NIPPV verdadera si disponible |
| Apneas recurrentes del prematuro | Cafeína y CPAP/NIPPV; si ventilación ineficaz, intubación |
| Fracaso de VNI o compromiso grave | Ventilación invasiva (Servo-i o SLE5000) |
| Insuficiencia respiratoria refractaria a VMC | Valorar VAFO con SLE5000 y traslado |

**Importante:** BiPhasic de VIASYS es CPAP de doble nivel, no equivalente a NIPPV. No prolongar una prueba de BiPhasic si existen criterios de intubación.

<a id="objetivos"></a>
## 2. Objetivos

Tras completar la transición neonatal, individualizar según EG y patología.

| Parámetro | Objetivo orientativo |
|---|---|
| SpO₂ en prematuro con SDR y oxígeno | 90–94%; alarmas 89–95% |
| SpO₂ en RNT sin objetivo específico | 92–96% |
| PaCO₂ habitual | 40–55 mmHg; evitar <35 mmHg y cambios bruscos |
| pH habitual | 7,25–7,45 |
| Hipercapnia permisiva en destete de prematuro seleccionado | pH >7,22, sin contraindicación |
| Vt convencional | 4–6 mL/kg (inicio habitual 5 mL/kg) |

SENeo 2023 (cap. 6.1) y el artículo de 2026 usan SpO₂ 90–95% en sus respectivos contextos; para el SDR del prematuro se adopta aquí 90–94% del cap. 3.21. En EHI, HTPP, cardiopatía y hernia diafragmática individualizar oxigenación y PaCO₂; no aplicar hipercapnia permisiva de rutina.

<a id="cpap"></a>
## 3. Alto flujo y CPAP

### Alto flujo (si existe equipo específico)

Flujo inicial 2 L/kg/min, hasta 8 L/min según dispositivo; FiO₂ según objetivo. Cánulas no oclusivas y humidificación activa. Reservar para casos leves seleccionados o destete; no utilizar como primera elección en SDR del prematuro. Si empeora, pasar a CPAP o escalar según gravedad. En destete, reducir FiO₂ y luego flujo hasta 2 L/min según tolerancia.

### CPAP: SLE1000 o VIASYS

| Parámetro | Inicio |
|---|---|
| Presión CPAP | **6 cmH₂O** (rango habitual 5–7; SDR 6–8) |
| FiO₂ | Según objetivo de SpO₂ |
| Flujo | Según sistema; si flujo continuo, orientativamente 8–10 L/min |
| Interfase | Mascarilla nasal o cánulas binasales cortas |
| Humidificación | Activa, calentada |
| Sonda orogástrica | Descompresión |

**SLE1000:** seleccionar modalidad CPAP con control de presión; el equipo regula el flujo para mantenerla. Ajustar presión y FiO₂ y comprobar línea de presión proximal, alarmas y circuito compatible. No programa ciclos NIPPV ni dos niveles. No fijar flujo manual si se utiliza el control automático de presión.

**VIASYS Infant Flow SiPAP:** seleccionar nCPAP; ajustar flujo de presión baja hasta alcanzar la CPAP deseada, comprobando la presión medida; ajustar FiO₂ y alarmas. Usar interfase y generador compatibles. En este sistema el flujo es un medio para obtener la presión, no el objetivo clínico.

### Si empeora con CPAP

1. Revisar posición de cabeza/cuello, permeabilidad de vía aérea, interfase, fugas, circuito, condensación y humidificación.
2. Si hay infrarreclutamiento, aumentar CPAP de 1 en 1 cmH₂O (8–9 cmH₂O como rango superior orientativo, no objetivo obligatorio).
3. Descartar neumotórax, valorar surfactante y escalada.
4. Si estabilidad clínica, poco distrés y FiO₂ <0,30, valorar reducción progresiva de CPAP hasta 4–5 cmH₂O y retirada.

<a id="vni"></a>
## 4. Ventilación no invasiva de doble nivel

### VIASYS Infant Flow: BiPhasic / BiPAP

| Parámetro | Inicio orientativo |
|---|---|
| Presión baja (CPAP) | 5–6 cmH₂O |
| Presión alta (P High) | 8–10 cmH₂O |
| Diferencia de presión | 2–4 cmH₂O |
| Frecuencia | 10–15 ciclos/min (hasta 20 según respuesta) |
| Tiempo en presión alta (T-High) | 0,6–1 s |
| FiO₂ | Según objetivo |

Seleccionar BiPhasic; ajustar flujos de presión baja y alta verificando ambas presiones medidas, frecuencia y T-High. BiPhasic tr solo si la versión lo permite y dispone de sensor respiratorio compatible (cápsula abdominal); verificar sincronización. No interpretar la presión alta como un incremento a sumar a la presión baja. El paciente respira espontáneamente en ambos niveles.

### NIPPV / SNIPPV (si hay dispositivo y configuración específicos)

No introducir estos parámetros de NIPPV en el modo BiPhasic del VIASYS. El SLE1000 no proporciona NIPPV. Confirmar disponibilidad de equipo y circuito neonatal autorizados para NIPPV antes de usarla.

| Parámetro | Inicio según SENeo 2026 | Escalada orientativa |
|---|---|---|
| PEEP | 5–6 cmH₂O | Individualizar según reclutamiento |
| PIP absoluta | 10–15 cmH₂O | Hasta 20 cmH₂O según respuesta y equipo |
| FR | 20–25 rpm | 40–45 rpm |
| Ti | 0,4–0,6 s | Individualizar |
| Flujo continuo | 8–15 L/min | Según equipo |
| FiO₂ | Según SpO₂ | Según SpO₂ |

En el SDR de alto riesgo (<32 semanas), el algoritmo de 2026 propone FR inicial 40 rpm. Preferir sincronización si disponible. SENeo 2023 proponía PIP inicial 18–25 cmH₂O; las presiones efectivas dependen de fugas y equipo. Si no se alcanza la asistencia necesaria, no demorar la intubación.

| Problema | Actuación |
|---|---|
| Hipoxemia | Optimizar reclutamiento y FiO₂ |
| Hipercapnia | Revisar fugas y asistencia; ajustar diferencial de presión/FR solo si modalidad apropiada y espiración suficiente |
| Apneas | Valorar cafeína, soporte con respaldo eficaz y necesidad de intubación |
| Lesión nasal | Alternar interfases, evitar presión excesiva sobre septo |
| Distensión abdominal | Descomprimir por sonda orogástrica |

<a id="intubacion"></a>
## 5. Fracaso de VNI e intubación

Tras optimizar la VNI, considerar intubación ante cualquiera de los siguientes criterios del artículo SENeo 2026:

| Parámetro | Criterio |
|---|---|
| Oxigenación | No alcanzar objetivo de SpO₂ o precisar FiO₂ >0,40 persistente pese a optimización |
| Ventilación | PaCO₂ >60 mmHg con pH <7,25 en proceso agudo |
| Apneas | >3/h que requieren intervención vigorosa |
| Clínica | Agotamiento, deterioro grave, inestabilidad hemodinámica o respiración espontánea ineficaz |

No esperar a cumplir umbrales gasométricos si ventilación ineficaz, apnea mantenida o deterioro grave. SENeo 2023 contemplaba FiO₂ >0,50 tras surfactante en prematuros, pCO₂ >65 con pH <7,20 o >4 apneas/h o más de una que precise VPPI; aquí se adopta la escalada más precoz de 2026.

### Surfactante (SDR del prematuro)

Valorar precozmente ante FiO₂ >0,30 con CPAP ≥6 cmH₂O y SDR compatible, o LUS >8 en contexto compatible. Preferir LISA si respiración espontánea eficaz y equipo entrenado.

| Poractant alfa 80 mg/mL | Dosis | Volumen |
|---|---|---|
| Primera dosis | 200 mg/kg | 2,5 mL/kg |
| Dosis adicionales | 100 mg/kg | 1,25 mL/kg |

Reevaluar a las 6 h; si FiO₂ ≥0,30 persistente y descartadas otras causas, valorar dosis adicional respetando intervalo de ficha técnica (aproximadamente 12 h para poractant alfa). No demorar intubación si existe fracaso grave.

<a id="invasiva"></a>
## 6. Ventilación mecánica invasiva convencional

### Programación inicial común

| Parámetro | Inicio orientativo |
|---|---|
| Modalidad | Sincronizada con volumen objetivo si disponible y fiable |
| Vt objetivo | **5 mL/kg** (4–6 mL/kg) |
| PEEP | 5–6 cmH₂O |
| Ti | 0,30–0,35 s (en PSV, Ti de respaldo si configurable) |
| FR de respaldo | 35–40 rpm; individualizar por patología |
| Rampa | 0,08–0,15 s si programable y según equipo |
| Trigger | Sensible, sin autociclado |
| FiO₂ | Según objetivo |
| Límite de presión | Individualizar según peso, patología, volumen obtenido y alarmas |

Vt objetivo (mL) = peso (kg) × Vt (mL/kg). Ejemplo: RN de 2,5 kg a 5 mL/kg → 12,5 mL. Comprobar que el equipo puede medir y programar de forma fiable ese volumen y el redondeo permitido.

### Servo-i (Maquet / Getinge)

| Elección | Configuración |
|---|---|
| PRVC (presión regulada por volumen) | Si categoría infantil y opción disponibles y Vt dentro del rango fiable: fijar Vt objetivo, PEEP, FR, Ti o I:E, trigger, rampa, FiO₂ y límite/alarma de presión. Asistencia por presión adaptada al volumen; no equivale exactamente al VG de todos los ventiladores neonatales. |
| PC (presión controlada) | Alternativa si PRVC no disponible o medición de Vt no fiable; ajustar presión sobre PEEP para lograr Vt espirado protector. |
| PS/CPAP o soporte de volumen | En respiración espontánea eficaz y con respaldo de apnea configurado; no utilizar sin respaldo adecuado. |
| SIMV + PS | Alternativa cuando se requiere control de ciclos mandatorios; evitar SIMV sin apoyo a respiraciones espontáneas como estrategia preferente. |

**En PC del Servo-i, la presión inspiratoria de control se expresa sobre PEEP.** Ejemplo ilustrativo: PEEP 5 y objetivo de PIP total 15 → presión sobre PEEP 10 cmH₂O. No es una prescripción universal de PIP. En PRVC, ajustar la alarma/límite según el funcionamiento descrito en el manual de la versión; comprobar PIP efectiva y volumen espirado.

Antes de conectar: seleccionar categoría infantil, prueba previa con circuito y humidificador reales, sensor/monitorización de volumen según configuración, comprobar fugas, rango mínimo y precisión de Vt. Ante Vt muy bajos o fugas importantes, considerar SLE5000 si la configuración resulta más adecuada; no asumir que PRVC controla de forma fiable cualquier volumen neonatal.

### SLE5000

| Elección | Configuración |
|---|---|
| PTV + TTV/VTV/VTOplus | Modalidad sincronizada tipo asistida-controlada con Vt objetivo si la opción está disponible. Programar Vt, Max PIP (límite), PEEP, FR de respaldo, Ti, trigger y FiO₂. |
| PSV + TTV/VTV, si compatible | Modalidad ciclada por flujo; configurar sensibilidad de terminación y respaldo de apnea según versión. |
| PTV sin VTV | Ajustar PIP/PEEP y Ti según Vt espirado y gasometría. |
| SIMV + PS | Alternativa en situaciones seleccionadas; vigilar volumen de ciclos espontáneos. |
| HFO Only | VAFO de rescate (ver apartado 9). |

Con TTV/VTV, comprobar sensor de flujo neonatal, calibración, fugas, límite de PIP y Vt alcanzado. El nombre y disponibilidad de la función dependen de versión. Las presiones del SLE pueden visualizarse en mbar: comprobar unidades (1 mbar ≈ 1,02 cmH₂O); en VMC la PIP es la presión pico total, no presión sobre PEEP.

### Tras la conexión

Confirmar posición traqueal con CO₂ exhalado cuando esté disponible, expansión y auscultación; comprobar profundidad mediante radiografía. Vigilar SpO₂, FC, TA, perfusión, Vt espirado, fugas, PIP efectiva, volumen minuto y curvas. Gasometría aproximadamente a los 20–30 min tras estabilización o antes si deterioro. Evitar sedación/relajación sistemáticas; analgesia según dolor e indicación.

<a id="ajustes"></a>
## 7. Ajuste de parámetros y resolución de problemas

| Alteración | Actuación |
|---|---|
| Hipoxemia | Aumentar temporalmente FiO₂; descartar tubo mal posicionado, obstrucción, neumotórax y atelectasia. Si infrarreclutamiento, aumentar PEEP de 1 en 1 valorando respuesta y hemodinámica. Considerar HTPP/surfactante. |
| Hipercapnia con VG | Comprobar Vt real, fugas, límite de PIP y mecánica. Si procede, aumentar Vt objetivo en pasos de 0,5 mL/kg dentro del rango protector o ajustar FR según tiempo espiratorio. |
| Hipercapnia sin VG | Si Vt insuficiente y causas corregidas, aumentar presión inspiratoria en pequeños pasos, controlando Vt. Ajustar FR si la espiración es suficiente. |
| Hipocapnia | Reducir Vt objetivo si excesivo o PIP sin VG; revisar FR total, autociclado y respuesta tras surfactante. |
| Flujo espiratorio no llega a cero | Atrapamiento: prolongar Te, normalmente reduciendo FR y/o Ti según patrón. |
| Vt objetivo no alcanzado con PIP en límite | Revisar tubo, fugas, distensibilidad, reclutamiento y límite de presión; no aumentarlo automáticamente. |
| PIP baja progresivamente con VG estable | Mejoría de distensibilidad: valorar destete. |
| PIP sube bruscamente | Descartar obstrucción, neumotórax, atelectasia o deterioro pulmonar. |

Tras cada cambio valorar efecto clínico, curvas, Vt y gasometría según gravedad. Evitar sobredistensión, hipocapnia, hiperoxia y cambios bruscos de PaCO₂.

<a id="patologia"></a>
## 8. Programación orientativa según patología

| Patología | PEEP (cmH₂O) | Vt (mL/kg) | Ti (s) | FR (rpm) |
|---|---|---|---|---|
| SDR del prematuro | 5–8 | 5–6 | 0,30–0,35 | 50–55 |
| Prematuro <28 sem | 5–6 | 4–6 | 0,30–0,35 | 40–60 |
| Neumonía/sepsis | 5–7 | 4–6 | 0,30–0,40 | 20–40 |
| Asfixia/EHI | 5–6 | 4–6 | 0,35–0,40 | 20–40 |
| Fuga aérea | Mínima eficaz | <6 | Corto | 40–55 si constante de tiempo corta |
| SAM restrictivo | 5–10 | 5,5–6 | Según curvas | 50 |
| SAM obstructivo | 4–5 | 5 | Según curvas | 30 |
| HTPP | 5–6 | 4–6 orientativo | Individualizar | Individualizar |
| DBP establecida | 6–8 | 6–8 | 0,35–0,45 | 20–40 |

Frecuencias orientativas del artículo 2026: ajustar a respiración espontánea, modalidad y constante de tiempo; no imponer FR que impida sincronización. Los Vt generales se integran con el rango protector de SENeo; individualizar.

- **SDR:** surfactante precoz; reevaluar Vt, PIP y FiO₂ inmediatamente tras administración. Extubación precoz si mejora.
- **SAM:** patrón restrictivo → reclutamiento; obstructivo → prolongar Te (orientativamente 0,7–1 s o más si necesario), vigilar auto-PEEP y fuga aérea. Puede coexistir ambos patrones.
- **HTPP:** SpO₂ pre/postductal, ecocardiografía, evitar hipoxemia, acidosis e hiperinsuflación. PaO₂ arterial orientativa 70–100 mmHg según artículo 2026; valorar NO inhalado/traslado según protocolo y disponibilidad. Evitar hiperventilación.
- **EHI:** evitar hipocapnia y variaciones de CO₂; considerar corrección por temperatura según protocolo de hipotermia.
- **Fuga aérea:** minimizar presiones y Vt, valorar VAFO en enfisema intersticial/fuga persistente. Neumotórax a tensión con compromiso clínico: descompresión urgente sin esperar imagen.

<a id="vafo"></a>
## 9. VAFO: SLE5000

Considerar rescate si hipoxemia/hipercapnia refractaria a VMC optimizada, necesidad de presiones crecientes, enfisema intersticial, fuga persistente, hemorragia pulmonar, atelectasia refractaria o HTPP grave. Activar precozmente coordinación con UCIN de referencia.

### Programación inicial: HFO Only, sin VG oscilatorio

El SLE5000 dispone de HFO y HFO+CMV; la función de volumen objetivo de la ventilación convencional no equivale a garantía de volumen oscilatorio. Según los manuales consultados no se dispone de VG en HFO. Usar HFO Only como modalidad de rescate cuando esté indicada, por personal entrenado.

| Parámetro | Inicio orientativo |
|---|---|
| FiO₂ | Igual a la previa inicialmente; ajustar a objetivo |
| Mean / PMA | 1–2 cmH₂O por encima de PMA previa si pulmón reclutable; igual en fuga aérea |
| Frecuencia | 8–15 Hz (mayor en RN más pequeño; individualizar) |
| Delta P / amplitud | 20–30 cmH₂O inicialmente, ajustar a oscilación torácica y gasometría |
| I:E | 1:2 (si disponible; comprobar efecto sobre amplitud) |

Comprobar las unidades del SLE5000, conexión, permeabilidad del tubo, oscilación simétrica y alarmas. Evitar cambios bruscos de amplitud o frecuencia sin vigilar CO₂.

| Problema | Ajuste |
|---|---|
| Hipoxemia con infrarreclutamiento | Aumentar PMA y titular FiO₂ |
| Hiperoxia | Reducir FiO₂; disminuir PMA cuando reclutamiento estable |
| Hipercapnia | Aumentar Delta P; si insuficiente, valorar reducir Hz en HFO sin VG |
| Hipocapnia | Reducir Delta P |
| Oscilación ausente/asimétrica | Revisar tubo, circuito, obstrucción, neumotórax y amplitud |

### Reclutamiento (solo si pulmón reclutable y estabilidad hemodinámica)

Aumentar PMA en pasos de 1 cmH₂O cada 3–5 min o más según estabilización de SpO₂, reduciendo FiO₂ al mejorar. Identificar presión de apertura; reducir PMA en pasos de 1 cmH₂O cada 10–15 min con vigilancia para identificar presión de cierre. Reclutar nuevamente y mantener PMA aproximadamente 2 cmH₂O por encima de la de cierre. Detener ante deterioro hemodinámico, sospecha de sobredistensión o fuga; no aplicar de forma indiscriminada en neumotórax/fuga aérea. Gasometría a los 20–30 min tras estabilización y radiografía tras reclutamiento o antes si no mejora.

**Nota de fuentes:** la tabla 3 del artículo SENeo 2026 parece intercambiar la fila de amplitud con/sin VG. Se utiliza la configuración coherente con la tabla 8 de SENeo 2023: amplitud manual sin VG. El volumen oscilatorio objetivo 1,5–2 mL/kg de equipos con VG no se programa como tal en el SLE5000.

<a id="deterioro"></a>
## 10. Deterioro brusco del RN intubado: DOPE

| Causa | Comprobar |
|---|---|
| D: Desplazamiento | Extubación, intubación selectiva |
| O: Obstrucción | Secreciones, acodamiento, permeabilidad |
| P: Neumotórax | Asimetría, deterioro súbito, ecografía si no retrasa tratamiento |
| E: Equipo | Desconexión, circuito, gases, fallo del respirador |

Solicitar ayuda, valorar FC/SpO₂/perfusión y expansión; aumentar temporalmente FiO₂ según gravedad. Si ventilación ineficaz, desconectar y ventilar manualmente con dispositivo de presión controlada y PEEP si disponible. Comprobar tubo y tratar causas reversibles. Si no se puede ventilar por el tubo, asegurar vía aérea y reintubar si indicado. Neumotórax a tensión: descompresión inmediata. Bradicardia grave persistente: protocolo de reanimación neonatal.

<a id="extubacion"></a>
## 11. Destete y extubación

Valorar diariamente. Son condiciones favorables: FiO₂ ≤0,30, PEEP 5–6, PIP efectiva baja y estable, gasometría aceptable, respiración espontánea eficaz, estabilidad hemodinámica y apneas controladas. No son criterios rígidos.

Reducir FiO₂ según objetivo; ajustar asistencia según mecánica y Vt, aprovechando reducción automática de PIP con VG. Optimizar cafeína en prematuros cuando indicada. Preparar interfase y soporte no invasivo antes de extubar: CPAP con SLE1000 o VIASYS; NIPPV sincronizada preferible en alto riesgo si disponible. BiPhasic no sustituye NIPPV verdadera en pacientes que la precisan. Vigilar trabajo respiratorio, apneas, gasometría y oxigenación tras extubación.

<a id="traslado"></a>
## 12. Criterios de traslado

Coordinar precozmente con UCIN de referencia si insuficiencia respiratoria progresiva, necesidad de ventilación que exceda capacidad local, VAFO sin personal entrenado, HTPP grave o necesidad de NO inhalado no disponible, fuga aérea persistente, inestabilidad hemodinámica o sospecha de patología quirúrgica. No retrasar estabilización ni intervenciones urgentes.

<a id="bibliografia"></a>
## 13. Bibliografía y manuales

1. González Pacheco N, Ramos Navarro C, Sánchez Luna M. Asistencia ventilatoria: ventilación mecánica no invasiva e invasiva. Protocolos SENeo 2023, cap. 6.1, pp. 565–575. [SENeo](https://seneo.es/publicaciones).
2. Aguar Carrascosa M, et al. Ventilación mecánica neonatal. An Pediatr. 2026;105:504319. [DOI](https://doi.org/10.1016/j.anpedi.2026.504319). Tablas 1–4 y figuras 1–2.
3. Remesal A. Distrés respiratorio del prematuro. Protocolos SENeo 2023, cap. 3.21, pp. 251–255.
4. Sweet DG, et al. European Consensus Guidelines on the Management of Respiratory Distress Syndrome: 2025. Neonatology. 2026. [DOI](https://doi.org/10.1159/000551062).
5. [VIASYS Infant Flow SiPAP: manual del operador](https://manualzz.com/doc/9303582/carefusion-sipap-infant-flow-sipap-operator-s-manual).
6. [SLE1000: fabricante](https://inspirationhealthcaregroup.com/product/sle1000/) · [Manual de usuario](https://www.manualslib.com/manual/1343727/Sle-Sle1000.html).
7. [Servo-i: manual de usuario, versión 6.0](https://manualzz.com/doc/6311731/x-user%C2%B4s-manual-servo-i-ventilator-system-v6.0).
8. [SLE5000: fabricante](https://inspirationhealthcaregroup.com/product/sle5000/) · [Manual de usuario](https://www.manualslib.com/manual/1330510/Sle-5000.html).

**Actualización:** 13/12/2026. Pendiente de validación institucional y comprobación con los manuales de las versiones instaladas, especialmente categoría infantil y rango de Vt del Servo-i, opciones de TTV/VTV del SLE5000, versión VIASYS y disponibilidad de NIPPV real. Los criterios prácticos de ajustes, destete y traslado son una síntesis clínica, no una transcripción de SENeo.
