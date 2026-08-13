SISTEMA DE AUTOGESTÃO DO LABORATÓRIO

Frontend conectado ao Supabase informado.

Inclui login, área da técnica, painel da coordenadora, planejamento diário, PCP, status e edição dos tempos.

Publicação: Vercel/Netlify ou outro host estático.
Depois da publicação, adicione o domínio em Supabase > Authentication > URL Configuration.

IMPORTANTE: config.js usa Publishable key. Nunca use service_role no frontend.
