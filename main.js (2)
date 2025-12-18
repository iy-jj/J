function goTo(id) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function confirmAge(ok) {
  if (ok) goTo('intro');
  else {
    alert('Acesso negado.');
    window.close();
  }
}

function checkAgreement() {
  document.getElementById('goSub').disabled = !document.getElementById('agree').checked;
}

function pay(type) {
  if (type === 1) alert('Ainda não foi adicionado forma de pagamento');
  else alert('Não temos opção de pagamento no momento');
}