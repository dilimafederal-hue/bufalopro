# BúfaloPro - Deploy Vercel

## Passo a passo (3 minutos)

1. **Descompacte** este zip
2. Vá em https://vercel.com/new
3. **Import** > Upload (arraste a pasta)
4. Em **Environment Variables**, adicione:
   - VITE_SUPABASE_URL = https://xxx.supabase.co
   - VITE_SUPABASE_ANON_KEY = eyJhbGci...
   - VITE_FAZENDA_NOME = Fazenda Marajó
   - VITE_FAZENDA_LOCAL = Belém-PA
5. Deploy

Pronto! Seu app estará em https://bufalopro.vercel.app

O app busca automaticamente /api/config e conecta ao Supabase.
