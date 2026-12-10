<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Liste du goûter</title>
<meta name="claude:search" content="Liste partagée du goûter de classe. Les élèves indiquent leur prénom, ce qu’ils apportent, la quantité et la catégorie (salé, sucré, boisson, autre). Page sobre avec tableau récapitulatif et compteur par catégorie. Ressemble à un tableau d’inscription ou à un doodle.">
<style>
:root{--bg:#f6f7f9;--card:#fff;--text:#1f2933;--muted:#5f6b7a;--line:#dde2e8;--accent:#1f4e79;--accent-text:#fff;--danger:#a12828;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#15191e;--card:#1e242b;--text:#e8ecf0;--muted:#9aa6b3;--line:#323b45;--accent:#6aa7dd;--accent-text:#0e1620;--danger:#f08a8a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#15191e;--card:#1e242b;--text:#e8ecf0;--muted:#9aa6b3;--line:#323b45;--accent:#6aa7dd;--accent-text:#0e1620;--danger:#f08a8a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,Arial,sans-serif}
main{max-width:760px;margin:0 auto;padding:20px 16px 40px}
h1{font-size:1.6rem;margin:0 0 4px}
.sub{color:var(--muted);margin:0 0 20px}
.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:16px;margin-bottom:18px}
h2{font-size:1.1rem;margin:0 0 12px}
form{display:grid;grid-template-columns:1fr 1fr;gap:12px}
label{display:flex;flex-direction:column;font-size:.9rem;color:var(--muted);gap:4px}
.full{grid-column:1/-1}
input,select{font:inherit;color:var(--text);background:var(--bg);border:1px solid var(--line);border-radius:6px;padding:9px 10px;width:100%}
input:focus,select:focus,button:focus-visible{outline:2px solid var(--accent);outline-offset:1px}
button{font:inherit;cursor:pointer;border-radius:6px;border:1px solid var(--accent);background:var(--accent);color:var(--accent-text);padding:10px 16px}
button.link{background:none;border:none;color:var(--danger);padding:4px 8px}
.stats{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px}
.chip{border:1px solid var(--line);border-radius:999px;padding:3px 12px;font-size:.9rem;color:var(--muted)}
.chip b{color:var(--text)}
.scroll{overflow-x:auto}
table{width:100%;border-collapse:collapse;min-width:480px}
th,td{text-align:left;padding:9px 8px;border-bottom:1px solid var(--line)}
th{font-size:.85rem;color:var(--muted);font-weight:600}
.msg{color:var(--muted);padding:8px 0}
.err{color:var(--danger)}
@media (max-width:520px){form{grid-template-columns:1fr}}
</style>
</head>
<body>
<main>
  <h1>Liste du goûter</h1>
  <p class="sub">Indique ton prénom et ce que tu apportes, afin d’éviter les doublons.</p>

  <section class="card">
    <h2>J’apporte…</h2>
    <form id="f">
      <label>Prénom
        <input id="prenom" required maxlength="40" autocomplete="given-name">
      </label>
      <label>Ce que j’apporte
        <input id="article" required maxlength="60" placeholder="ex. : gâteau au yaourt">
      </label>
      <label>Quantité
        <input id="qte" maxlength="30" placeholder="ex. : 1 gâteau, 2 paquets">
      </label>
      <label>Catégorie
        <select id="cat">
          <option>Salé</option><option>Sucré</option><option>Boisson</option><option>Autre</option>
        </select>
      </label>
      <label class="full">Remarque (allergènes, sans porc, etc.)
        <input id="note" maxlength="100">
      </label>
      <div class="full"><button type="submit" id="ok">Ajouter à la liste</button></div>
    </form>
    <p id="status" class="msg" role="status"></p>
  </section>

  <section class="card">
    <h2>Ce qui est prévu</h2>
    <div class="stats" id="stats"></div>
    <div class="scroll">
      <table>
        <thead><tr><th>Prénom</th><th>Article</th><th>Quantité</th><th>Catégorie</th><th>Remarque</th><th></th></tr></thead>
        <tbody id="rows"></tbody>
      </table>
    </div>
    <p id="empty" class="msg">Chargement…</p>
  </section>
</main>

<script>
(function(){
  var CATS=["Salé","Sucré","Boisson","Autre"];
  var db=null, col=null, loaded=false;
  var $=function(i){return document.getElementById(i)};

  function td(tr,text){var c=document.createElement("td");c.textContent=text||"";tr.appendChild(c);return c}

  function render(docs){
    var rows=$("rows"); rows.innerHTML="";
    var items=docs.map(function(d){var v=d.data();v._id=d.id;return v})
      .sort(function(a,b){return (a.createdAt||0)-(b.createdAt||0)});
    items.forEach(function(v){
      var tr=document.createElement("tr");
      td(tr,v.prenom);td(tr,v.article);td(tr,v.qte);td(tr,v.cat);td(tr,v.note);
      var last=td(tr,"");
      var b=document.createElement("button");b.className="link";b.type="button";b.textContent="Retirer";
      b.onclick=function(){
        if(confirm("Retirer « "+v.article+" » de la liste ?")){
          col.doc(v._id).delete().catch(function(){$("status").textContent="Suppression impossible.";$("status").className="msg err"});
        }
      };
      last.appendChild(b);
      rows.appendChild(tr);
    });
    var stats=$("stats"); stats.innerHTML="";
    CATS.forEach(function(c){
      var n=items.filter(function(v){return v.cat===c}).length;
      var s=document.createElement("span");s.className="chip";
      s.appendChild(document.createTextNode(c+" : "));
      var b=document.createElement("b");b.textContent=n;s.appendChild(b);stats.appendChild(s);
    });
    var e=$("empty");
    e.className="msg";
    e.textContent=items.length?"":"Personne ne s’est encore inscrit.";
    e.style.display=items.length?"none":"block";
  }

  function fail(text){
    var e=$("empty");e.className="msg err";e.style.display="block";e.textContent=text;
  }

  $("f").addEventListener("submit",function(ev){
    ev.preventDefault();
    if(!col){fail("Connexion impossible : ouvre la page depuis ton compte.");return}
    var st=$("status");st.className="msg";st.textContent="Enregistrement…";
    var id="g"+Date.now().toString(36)+Math.random().toString(36).slice(2,6);
    col.doc(id).set({
      prenom:$("prenom").value.trim(),
      article:$("article").value.trim(),
      qte:$("qte").value.trim(),
      cat:$("cat").value,
      note:$("note").value.trim(),
      createdAt:Date.now()
    }).then(function(){
      st.textContent="C’est noté, merci !";
      $("article").value="";$("qte").value="";$("note").value="";
    }).catch(function(){
      st.className="msg err";st.textContent="Enregistrement refusé. Vérifie que tu es bien connecté(e).";
    });
  });

  var timer=setTimeout(function(){if(!loaded)fail("Chargement trop long. Recharge la page.")},10000);

  claude.use("db").then(function(d){
    db=d;
    if(!db){clearTimeout(timer);fail("La liste n’est pas disponible : connecte-toi pour la voir et la remplir.");return}
    col=db.collection("gouter");
    col.onSnapshot(function(snap){
      loaded=true;clearTimeout(timer);render(snap.docs);
    },function(){clearTimeout(timer);fail("Impossible de lire la liste.")});
  }).catch(function(){clearTimeout(timer);fail("La liste n’est pas disponible.")});
})();
</script>
</body>
</html>
