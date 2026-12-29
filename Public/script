const toggle = document.querySelector('.menu-toggle');
const nav = document.querySelector('.main-nav');
toggle?.addEventListener('click', () => {
  const open = nav.classList.toggle('open');
  toggle.setAttribute('aria-expanded', String(open));
  toggle.setAttribute('aria-label', open ? 'Close navigation' : 'Open navigation');
});
document.querySelectorAll('.main-nav a').forEach(link => link.addEventListener('click', () => {
  nav.classList.remove('open');
  toggle?.setAttribute('aria-expanded', 'false');
}));
document.querySelectorAll('[data-category]').forEach(link => link.addEventListener('click', () => {
  const select = document.querySelector('#category');
  if (select) select.value = link.dataset.category;
}));
document.querySelector('#year').textContent = new Date().getFullYear();
document.querySelector('#enquiryForm').addEventListener('submit', event => {
  event.preventDefault();
  const form = new FormData(event.currentTarget);
  const subject = encodeURIComponent(`Adity Infra enquiry — ${form.get('category') || 'Equipment requirement'}`);
  const body = encodeURIComponent(
    `Name: ${form.get('name')}\nEmail: ${form.get('email')}\nPhone: ${form.get('phone')}\nEquipment: ${form.get('category')}\n\nRequirement:\n${form.get('message') || ''}`
  );
  window.location.href = `mailto:info@adityinfra.com?subject=${subject}&body=${body}`;
  document.querySelector('#formNote').textContent = 'Your email app should open with the enquiry details. Please replace the sample email address before publishing.';
});
