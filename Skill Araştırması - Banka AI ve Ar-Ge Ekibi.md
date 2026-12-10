# Skill Araştırması – Banka AI ve Ar-Ge Ekibi

> Bağlam: Bankanın teknoloji şirketinde agentic altyapı, uçtan uca yazılım, ajan, MCP, skill ve GenAI altyapısı geliştiren ekip. Bugün GitHub Copilot SDK kullanılıyor, ileride Claude'a geçiş olabilir. Şirket kuralları, güvenlik yapıları ve yerel LLM sunucuları var.
>
> Hazırlanma tarihi: Aralık 2026

## Karar türleri

| Karar | Anlamı |
| --- | --- |
| **Doğrudan kullan** | Olduğu gibi (inceleme kapısından geçtikten sonra) kullanılabilir |
| **Uyarla** | Hazır, ama şirket kurallarına / altyapısına göre fork'lanıp değiştirilmeli |
| **Sıfırdan yaz** | Hazırı yok; ekibe özel yeni skill önerisi |
| **Altyapı / araç** | Skill değil; skill'leri çalıştıran, dağıtan, tarayan veya ölçen araç |
| **Rehber / çerçeve** | Skill değil; inceleme ve yönetişim için referans çerçeve |

Öncelik: **P1** = hemen, **P2** = bu çeyrek, **P3** = izle / koşullu.

---

## 1. Özet tablo

| # | Karar | Öncelik | Skill / kaynak | Kategori |
| --- | --- | --- | --- | --- |
| 1 | Altyapı / araç | P1 | [Agent Skills açık standardı (agentskills.io)](https://agentskills.io/specification) | Standart |
| 2 | Altyapı / araç | P1 | [Copilot SDK – skillDirectories / disabledSkills + BYOK](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/skills) | Runtime |
| 3 | Altyapı / araç | P1 | [Microsoft APM (Agent Package Manager)](https://github.com/microsoft/apm) | Dağıtım ve yönetişim |
| 4 | Altyapı / araç | P2 | [gh skill (GitHub CLI)](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) | Dağıtım |
| 5 | Doğrudan kullan | P1 | [skill-creator (anthropics/skills)](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Skill yazma ve kalite |
| 6 | Uyarla | P2 | [skill-creator (microsoft/skills)](https://github.com/microsoft/skills) | Skill yazma ve kalite |
| 7 | Uyarla | P2 | [NVIDIA SkillEvaluator (+ SkillSpector)](https://github.com/NVIDIA/SkillEvaluator) | Skill yazma ve kalite |
| 8 | Uyarla | P1 | [Superpowers (obra/superpowers)](https://github.com/obra/superpowers) | Uçtan uca geliştirme metodolojisi |
| 9 | Uyarla | P1 | [GitHub Spec Kit](https://github.com/github/spec-kit) | Uçtan uca geliştirme metodolojisi |
| 10 | Doğrudan kullan | P1 | [mcp-builder (anthropics/skills)](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) | MCP ve ajan geliştirme |
| 11 | Uyarla | P1 | [microsoft/skills – copilot-sdk ve MCP builder](https://github.com/microsoft/skills) | MCP ve ajan geliştirme |
| 12 | Doğrudan kullan | P2 | [Agent Skills for Context Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | MCP ve ajan geliştirme |
| 13 | Uyarla | P3 | [LangChain Skills (koşullu)](https://github.com/langchain-ai/langchain-skills) | MCP ve ajan geliştirme |
| 14 | Doğrudan kullan | P2 | [webapp-testing (anthropics/skills)](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) | Test |
| 15 | Doğrudan kullan | P3 | [Doküman skill'leri: docx / xlsx / pptx / pdf](https://github.com/anthropics/skills) | Teslimat |
| 16 | Uyarla | P1 | [Trail of Bits Skills](https://github.com/trailofbits/skills) | Güvenlik |
| 17 | Doğrudan kullan | P1 | [semgrep/skills – code-security (+ llm-security)](https://github.com/semgrep/skills) | Güvenlik |
| 18 | Rehber / çerçeve | P1 | [OWASP Agentic Skills Top 10 (AST10)](https://owasp.org/www-project-agentic-skills-top-10/) | Güvenlik ve yönetişim |
| 19 | Altyapı / araç | P1 | [Cisco AI Defense skill-scanner](https://github.com/cisco-ai-defense/skill-scanner) | Güvenlik |
| 20 | Altyapı / araç | P3 | [Snyk Agent Scan (dikkatli kullanım)](https://github.com/snyk/agent-scan) | Güvenlik |
| 21 | Uyarla | P2 | [anthropics/financial-services](https://github.com/anthropics/financial-services) | Bankacılık alanı |
| 22 | Uyarla | P2 | [Awesome GitHub Copilot](https://github.com/github/awesome-copilot) | Koleksiyon |
| 23 | Uyarla | P3 | [Anthropic resmi Claude Code plugin'leri](https://github.com/anthropics/claude-plugins-official) | Uçtan uca geliştirme metodolojisi |
| 24 | Sıfırdan yaz | P1 | kurumsal-mcp-sunucu-sablonu | MCP ve ajan geliştirme |
| 25 | Sıfırdan yaz | P1 | skill-guvenlik-inceleme-kapisi | Güvenlik ve yönetişim |
| 26 | Sıfırdan yaz | P1 | skill-eval-harness (yerel modellerle) | Skill yazma ve kalite |
| 27 | Sıfırdan yaz | P1 | veri-siniflandirma-ve-model-yonlendirme | Güvenlik ve yönetişim |
| 28 | Sıfırdan yaz | P2 | ic-sdk-ve-api-rehberi | MCP ve ajan geliştirme |
| 29 | Sıfırdan yaz | P2 | uretim-degisiklik-paketi | Uçtan uca geliştirme metodolojisi |
| 30 | Sıfırdan yaz | P2 | ai-uretim-izlenebilirlik-kaydi | Güvenlik ve yönetişim |
| 31 | Sıfırdan yaz | P3 | yerel-llm-servis-runbook | Altyapı |
| 32 | Sıfırdan yaz | P2 | teknoloji-radari (haftalık) | Kendini güncel tutma |
| 33 | Uyarla | P2 | [gstack (garrytan/gstack)](https://github.com/garrytan/gstack) | Uçtan uca geliştirme metodolojisi |
| 34 | Doğrudan kullan | P1 | [Matt Pocock Skills (mattpocock/skills)](https://github.com/mattpocock/skills) | Uçtan uca geliştirme metodolojisi |
| 35 | Uyarla | P3 | [ECC – Everything Claude Code (affaan-m/ECC)](https://github.com/affaan-m/ECC) | Koleksiyon |
| 36 | Doğrudan kullan | P3 | [UI UX Pro Max (nextlevelbuilder/ui-ux-pro-max-skill)](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Tasarım / frontend |

---

## 2. Detaylı katalog

### 1. Agent Skills açık standardı (agentskills.io)
**Karar:** Altyapı / araç · **Öncelik:** P1 · **Kategori:** Standart · **Link:** https://agentskills.io/specification

- **Ne işe yarar:** SKILL.md + `scripts/`, `references/`, `assets/` klasör formatı. Ajan yalnızca ad ve açıklamayı sürekli görür; tam talimatlar görev gerektirdiğinde yüklenir (progressive disclosure).
- **Kullanım senaryoları:** Kurum içi tüm skill'ler için tek format; Copilot SDK'dan Claude'a geçişte skill'leri yeniden yazmadan taşımak; kendi ajan ürünlerinize skill yükleyicisi yazarken referans.
- **Avantajlar:** Anthropic standardı Linux Foundation altındaki AAIF'e bağışladı; GitHub Copilot, VS Code, Cursor, ChatGPT dahil 70+ platform destekliyor. Copilot `.github/skills` yanında `.claude/skills` ve `.agents/skills` klasörlerini de okuyor → taşınabilirlik yüksek.
- **Dezavantajlar / riskler:** Spesifikasyon çok küçük, bazı alanlar gevşek tanımlı (ör. `metadata`). `allowed-tools` gibi alanların davranışı platformdan platforma değişebilir.
- **Şirkete uyarlama:** İç "skill yazım standardı" çıkarın: isimlendirme, description kalıbı (ne yapar + ne zaman kullanılır), SKILL.md < 500 satır, zorunlu `evals/` klasörü, metadata'da sahip / sürüm / veri sınıfı / risk seviyesi.

### 2. Copilot SDK – skillDirectories / disabledSkills + BYOK
**Karar:** Altyapı / araç · **Öncelik:** P1 · **Kategori:** Runtime · **Link:** https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/skills

- **Ne işe yarar:** Copilot SDK oturumuna skill klasörleri vermenizi ve bazılarını kapatmanızı sağlar. BYOK ile Ollama, vLLM, LiteLLM gibi OpenAI uyumlu yerel uç noktalara bağlanır.
- **Kullanım senaryoları:** Geliştirdiğiniz ajanlara rol bazlı skill paketi yüklemek; skill'leri kendi yerel LLM sunucularınızda çalıştırıp test etmek; skill'leri programatik test eden bir harness kurmak.
- **Avantajlar:** Copilot CLI ile aynı ajan runtime'ı; Node, Python, Go, .NET, Java SDK'ları. BYOK'ta GitHub kimlik doğrulaması gerekmiyor → kapalı ağ senaryosuna uygun.
- **Dezavantajlar / riskler:** Public preview, API değişebilir. BYOK'ta model listesini `onListModels` ile kendiniz vermeniz gerekebilir. Skill seçimi modelin description'ı doğru yorumlamasına bağlı → küçük yerel modellerde tetikleme ayrıca test edilmeli.
- **Şirkete uyarlama:** Ortam bazlı (dev/test/prod) skill dizinleri ve `disabledSkills` listesi tutun; prod'da yalnızca onaylı, sürümü sabitlenmiş skill klasörü mount edilsin.

### 3. Microsoft APM (Agent Package Manager)
**Karar:** Altyapı / araç · **Öncelik:** P1 · **Kategori:** Dağıtım ve yönetişim · **Link:** https://github.com/microsoft/apm

- **Ne işe yarar:** `apm.yml` manifestinde skill, prompt, instruction, hook, plugin ve MCP sunucularını tanımlar; lockfile tam sürümleri ve içerik hash'lerini sabitler.
- **Kullanım senaryoları:** Her projede tek komutla (`apm install`) aynı ajan kurulumu; Copilot → Claude geçişinde aynı manifestle iki harness'ı beslemek; ekip genelinde skill sürüm yönetimi.
- **Avantajlar:** GitLab, Azure DevOps, Bitbucket, Gitea dahil herhangi bir git sunucusundan paket çekebilir. Org genelinde `apm-policy.yml` ile kaynak ve primitive beyaz listesi tanımlanabilir. MIT lisanslı.
- **Dezavantajlar / riskler:** Genç ve hızlı değişen proje; kurum içi git proxy / sertifika ayarları gerekebilir; ekip için yeni bir araç.
- **Şirkete uyarlama:** İç git'te ayrı bir "agent-packages" alanı açın; `apm-policy.yml` ile yalnızca iç kaynaklara izin verin; CI'da lockfile hash doğrulaması yapın.

### 4. gh skill (GitHub CLI)
**Karar:** Altyapı / araç · **Öncelik:** P2 · **Kategori:** Dağıtım · **Link:** https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills

- **Ne işe yarar:** GitHub repolarından skill arama, kurma, güncelleme ve yayınlama; hedef ajana göre doğru klasöre kurar.
- **Kullanım senaryoları:** Geliştiricilerin onaylı iç repodan skill kurması; aynı skill'i hem Copilot hem Claude Code için kurmak.
- **Avantajlar:** Resmi GitHub aracı; `--agent` parametresiyle farklı ajanlara kurulum.
- **Dezavantajlar / riskler:** Public preview (GitHub CLI 2.90.0+ gerekir). Public repolardan kurulumu çok kolaylaştırır → politika ile sınırlanmazsa tedarik zinciri riski.
- **Şirkete uyarlama:** Yalnızca kurum içi skills reposuna izin verin; public kaynaklı kurulumları proxy / politika ile engelleyin.

### 5. skill-creator (anthropics/skills)
**Karar:** Doğrudan kullan · **Öncelik:** P1 · **Kategori:** Skill yazma ve kalite · **Link:** https://github.com/anthropics/skills/tree/main/skills/skill-creator

- **Ne işe yarar:** Yeni skill oluşturma, mevcutları iyileştirme ve skill performansını ölçme (eval) döngüsü sunan meta-skill.
- **Kullanım senaryoları:** Ekipteki tekrar eden iş akışlarını (yeni MCP sunucusu açma, PR açıklaması, release notu, mimari doküman) skill'e çevirmek; description'ları doğru tetiklenecek şekilde iyileştirmek.
- **Avantajlar:** Anthropic'in resmi skill'i; ölç-iyileştir döngüsü dahil; standart formatta çıktı verir.
- **Dezavantajlar / riskler:** Claude odaklı ifadeler içerir; Copilot veya yerel modelle kullanırken eval adımlarının uyarlanması gerekebilir.
- **Şirkete uyarlama:** Şablonu iç standardınızla (sahip, sürüm, veri sınıfı, risk alanları) genişletin; Türkçe / İngilizce açıklama politikası belirleyin (tetikleme dili testi dahil).

### 6. skill-creator (microsoft/skills)
**Karar:** Uyarla · **Öncelik:** P2 · **Kategori:** Skill yazma ve kalite · **Link:** https://github.com/microsoft/skills

- **Ne işe yarar:** SDK/API skill'leri için rehber: paket adı ve dokümantasyon kaynağı verilmeden skill üretmez, "önce güncel dokümana bak" yaklaşımını ve sabit bölüm sırasını uygular.
- **Kullanım senaryoları:** Kurum içi SDK'larınız, ortak kütüphaneleriniz ve iç API'leriniz için skill üretmek.
- **Avantajlar:** SDK skill'leri için net yapı (kurulum, kimlik doğrulama, kalıplar); ajanın eski API kalıplarını kullanmasını azaltır.
- **Dezavantajlar / riskler:** Azure / Microsoft Foundry odaklı örnekler; Microsoft Learn MCP referansları kapalı ağda çalışmaz.
- **Şirkete uyarlama:** Microsoft Learn MCP yerine iç dokümantasyon MCP'nizi / portalınızı koyun; bölüm sırasını iç SDK skill şablonu olarak kullanın.

### 7. NVIDIA SkillEvaluator (+ SkillSpector)
**Karar:** Uyarla · **Öncelik:** P2 · **Kategori:** Skill yazma ve kalite · **Link:** https://github.com/NVIDIA/SkillEvaluator

- **Ne işe yarar:** Skill'i üç katmanda değerlendirir: deterministik doğrulama (güvenlik taraması dahil), katalogdaki diğer skill'lerle anlamsal çakışma, sandbox'ta skill'li ve skill'siz canlı ajan testi ("Skill Lift").
- **Kullanım senaryoları:** İç skill kataloğunuz için yayın öncesi kalite kapısı; benzer skill'lerin çakışmasını yakalamak; yönetime skill'in sağladığı farkı sayıyla raporlamak.
- **Avantajlar:** Açık kaynak; LLM sağlayıcısı yapılandırılabilir; `evals/evals.json` formatı CI'ya bağlanabilir.
- **Dezavantajlar / riskler:** Canlı test için Docker / yerel / bulut sandbox ve ajan kimlik bilgileri gerekir. Varsayılan örnekler NVIDIA Build bulutunu kullanır → kapalı ağda iç uç noktaya yönlendirme gerekir (desteği doğrulayın).
- **Şirkete uyarlama:** Sağlayıcıyı iç vLLM uç noktanıza yönlendirin; 3. katman testini Copilot SDK tabanlı ajanınızla koşun; `evals.json` formatını iç standart yapın.

### 8. Superpowers (obra/superpowers)
**Karar:** Uyarla · **Öncelik:** P1 · **Kategori:** Uçtan uca geliştirme metodolojisi · **Link:** https://github.com/obra/superpowers

- **Ne işe yarar:** Brainstorming → spec → plan → görev başına yeni alt-ajan + iki aşamalı inceleme (önce spec uyumu, sonra kod kalitesi) → TDD → sistematik debug → code review → git worktree. `writing-skills` ile skill'lere de TDD uygular.
- **Kullanım senaryoları:** Uçtan uca projelerde hızlı ama kaliteli teslim; uzun görevlerde bağlam kirlenmesini önleyen alt-ajan akışı; uygulamaya geçmeden önce zorunlu insan onayı.
- **Avantajlar:** Her yol uygulamadan önce açık bir insan kararında durur → banka denetimine uygun. MIT; birçok harness'a kurulabiliyor.
- **Dezavantajlar / riskler:** Küçük işlerde fazla tören; katı TDD her repoya uymayabilir; Copilot'ta alt-ajan davranışı Claude Code ile birebir aynı olmayabilir. Brainstorming'in görsel yardımcısı varsayılan olarak logoyu projenin sitesinden yüklüyor → kapalı ağda kapatın.
- **Şirkete uyarlama:** Spec / plan şablonlarına iç mimari kurul ve güvenlik kontrol listesi alanlarını ekleyin; TDD kuralını proje tipine göre esnetin (kendi talimatlarınız skill'den öncelikli).

### 9. GitHub Spec Kit
**Karar:** Uyarla · **Öncelik:** P1 · **Kategori:** Uçtan uca geliştirme metodolojisi · **Link:** https://github.com/github/spec-kit

- **Ne işe yarar:** Spec-Driven Development: constitution → specify → clarify → plan → tasks → implement. Copilot dahil çok sayıda ajanla çalışır; bazı ajanlarda skills modunda skill olarak kurulur.
- **Kullanım senaryoları:** Yeni ürün / özelliklerde gereksinimi koda dönüşmeden netleştirmek; brownfield projelerde spec çıkarmak; spec ve planı denetim kanıtı olarak repoda saklamak.
- **Avantajlar:** GitHub'ın resmi, MIT lisanslı aracı; extension / preset ekosistemi; tüm çıktılar repoda dosya → izlenebilirlik.
- **Dezavantajlar / riskler:** Küçük değişiklikler için ağır; extension'lar topluluk kaynaklı → ayrıca incelenmeli.
- **Şirkete uyarlama:** Constitution dosyasına banka kurallarını (güvenlik, KVKK, loglama, onay süreçleri) yazın; kendi preset'inizi oluşturup tüm ekiplere açın.

### 10. mcp-builder (anthropics/skills)
**Karar:** Doğrudan kullan · **Öncelik:** P1 · **Kategori:** MCP ve ajan geliştirme · **Link:** https://github.com/anthropics/skills/tree/main/skills/mcp-builder

- **Ne işe yarar:** Python (FastMCP) veya Node/TypeScript ile kaliteli MCP sunucusu tasarlama ve kurma rehberi; en iyi uygulamalar, dil rehberleri ve değerlendirme referansları içerir.
- **Kullanım senaryoları:** İç sistemleriniz (servis katmanı, ticket, CMDB, log platformu vb.) için MCP sunucusu geliştirme; mevcut MCP'leri gözden geçirme.
- **Avantajlar:** Ham endpoint yerine iş akışı odaklı araç tasarımı; değerlendirme rehberi dahil; Apache 2.0.
- **Dezavantajlar / riskler:** Kurumsal kimlik doğrulama, yetkilendirme, denetim kaydı ve veri maskeleme konularını sizin standardınıza göre kapsamaz.
- **Şirkete uyarlama:** Aşağıdaki "kurumsal-mcp-sunucu-sablonu" skill'iyle birlikte kullanın; `references/` altına iç auth ve loglama kalıplarını ekleyin.

### 11. microsoft/skills – copilot-sdk ve MCP builder skill'leri
**Karar:** Uyarla · **Öncelik:** P1 · **Kategori:** MCP ve ajan geliştirme · **Link:** https://github.com/microsoft/skills

- **Ne işe yarar:** copilot-sdk skill'i: oturum, özel araç, streaming, hook, MCP, BYOK, kalıcılık, custom agent ve dağıtım kalıpları. MCP builder: Python, Node/TS ve C#/.NET ile MCP sunucusu.
- **Kullanım senaryoları:** Copilot SDK ile ajan ürünleri geliştirmek; .NET / Java ağırlıklı stack'te MCP sunucusu yazmak.
- **Avantajlar:** Microsoft bakımlı, test ve eval'leri olan repo; copilot-sdk skill'i doğrudan mevcut stack'inize uyuyor.
- **Dezavantajlar / riskler:** Kataloğun çoğu Azure / Foundry odaklı → on-prem'de gereksiz. Çok sayıda skill'i toptan kurmak tetikleme karmaşası yaratır.
- **Şirkete uyarlama:** Yalnızca copilot-sdk ve MCP skill'lerini fork'layıp iç repoya alın; Azure referanslarını iç altyapınızla değiştirin.

### 12. Agent Skills for Context Engineering
**Karar:** Doğrudan kullan · **Öncelik:** P2 · **Kategori:** MCP ve ajan geliştirme · **Link:** https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering

- **Ne işe yarar:** Context ve harness mühendisliği: bağlam temelleri, bağlam optimizasyonu, çoklu ajan kalıpları (supervisor vb.), ajan değerlendirmesi, hafıza.
- **Kullanım senaryoları:** Agentic altyapı kararları (tek ajan mı çoklu ajan mı, bağlam bütçesi, hafıza tasarımı); yerel LLM'lerin kısıtlı bağlam penceresinde verimlilik.
- **Avantajlar:** MIT; skill'ler araç / script içermiyor, yalnızca akıl yürütmeyi yönlendiriyor → güvenlik riski düşük. Geniş topluluk kabulü.
- **Dezavantajlar / riskler:** Topluluk projesi, kalite skill'den skill'e değişir; bazı kısımlar modelin zaten bildiği genel bilgiyi tekrarlayabilir.
- **Şirkete uyarlama:** Onaylı orkestrasyon kalıplarınızı ve token bütçelerinizi ekleyerek "iç ajan mimarisi" skill'ine dönüştürün.

### 13. LangChain Skills (koşullu)
**Karar:** Uyarla · **Öncelik:** P3 · **Kategori:** MCP ve ajan geliştirme · **Link:** https://github.com/langchain-ai/langchain-skills

- **Ne işe yarar:** LangChain, LangGraph ve Deep Agents ile ajan geliştirme: framework seçimi, RAG, kalıcılık, HITL, eval mühendisliği.
- **Kullanım senaryoları:** Agentic altyapıda LangGraph kullanıyorsanız ajan iskeletleri, RAG hattı ve değerlendirme.
- **Avantajlar:** Resmi LangChain skill'leri; framework seçimi skill'i mimari kararı hızlandırır.
- **Dezavantajlar / riskler:** Proje erken geliştirme aşamasında, içerik değişebilir; LangSmith'e yönlendiren kısımlar bulut servisine bağlı.
- **Şirkete uyarlama:** Yalnızca kullandığınız framework'ün skill'lerini alın; LangSmith yerine iç gözlemlenebilirlik aracınızı yazın.

### 14. webapp-testing (anthropics/skills)
**Karar:** Doğrudan kullan · **Öncelik:** P2 · **Kategori:** Test · **Link:** https://github.com/anthropics/skills/tree/main/skills/webapp-testing

- **Ne işe yarar:** Playwright ile yerel web uygulamalarını test edip arayüzü doğrulama.
- **Kullanım senaryoları:** İç portalların ve ajan arayüzlerinin uçtan uca testleri; regresyon kontrolü.
- **Avantajlar:** Basit, script'li ve resmi.
- **Dezavantajlar / riskler:** Tarayıcı ve Playwright kurulumu gerekir; kimlik doğrulamalı iç uygulamalarda test kullanıcısı yönetimi sizde.
- **Şirkete uyarlama:** Test ortamı URL'lerini ve test hesabı kullanımını kural olarak ekleyin; prod URL'lerini açıkça yasaklayın.

### 15. Doküman skill'leri: docx / xlsx / pptx / pdf (anthropics/skills)
**Karar:** Doğrudan kullan · **Öncelik:** P3 · **Kategori:** Teslimat · **Link:** https://github.com/anthropics/skills

- **Ne işe yarar:** Word, Excel, PowerPoint ve PDF dosyası oluşturma, okuma ve düzenleme.
- **Kullanım senaryoları:** Proje dokümantasyonu, yönetime sunum, test raporu ve mimari doküman çıktısı.
- **Avantajlar:** Üretim kalitesinde; Claude ürünlerinde yerleşik olarak kullanılıyor.
- **Dezavantajlar / riskler:** Bu dört skill açık kaynak değil, "source-available" lisanslı → kurum içinde değiştirip dağıtmadan önce hukukla kontrol edin.
- **Şirkete uyarlama:** Kurumsal şablonlarınızı (logo, gizlilik sınıfı etiketi vb.) `assets/` altına koyan ince bir sarmalayıcı skill yazın.

### 16. Trail of Bits Skills
**Karar:** Uyarla · **Öncelik:** P1 · **Kategori:** Güvenlik · **Link:** https://github.com/trailofbits/skills

- **Ne işe yarar:** Güvenlik denetimi skill'leri: CodeQL / Semgrep statik analiz ve SARIF birleştirme, diferansiyel (PR) inceleme, varyant analizi, insecure-defaults, fp-check (yanlış pozitif doğrulama), GitHub Actions'taki AI ajan açıklarını denetleyen agentic-actions-auditor.
- **Kullanım senaryoları:** PR bazlı güvenlik incelemesi; SAST bulgularının triage'ı; CI'da çalışan AI ajanlarının workflow güvenliği.
- **Avantajlar:** Gerçek denetimlerde kullanılan, güvenlik firmasından gelen skill'ler; Claude Code ve Codex'e kurulum yolu var.
- **Dezavantajlar / riskler:** Lisans CC BY-SA 4.0 → türev skill'lerde aynı lisansla paylaşma yükümlülüğü doğabilir, hukukla değerlendirin. Claude Code plugin yapısında → Copilot için klasör uyarlaması gerekebilir.
- **Şirkete uyarlama:** Yalnızca gereken plugin'leri fork'layın; kural setlerini iç Semgrep / CodeQL kurallarınıza yönlendirin; dışarı metrik veya istek gönderen adımları kapatın.

### 17. semgrep/skills – code-security (+ llm-security)
**Karar:** Doğrudan kullan · **Öncelik:** P1 · **Kategori:** Güvenlik · **Link:** https://github.com/semgrep/skills

- **Ne işe yarar:** OWASP Top 10, altyapı güvenliği (Terraform, Kubernetes, Docker) ve 15+ dilde güvenli kodlama kuralları; kod yazarken ve incelerken başvurulur. Repoda LLM uygulama güvenliği için ayrı bir skill de var.
- **Kullanım senaryoları:** Ajanın ürettiği kodun güvenli kodlama kurallarına uyması; IaC incelemesi; GenAI uygulamalarınızda LLM'e özgü riskler.
- **Avantajlar:** Kurallar CWE / OWASP referanslı; script çalıştırmıyor, rehber niteliğinde → düşük risk; kurulumu basit.
- **Dezavantajlar / riskler:** Beta; açık kaynak Semgrep kurallarından büyük ölçüde otomatik dönüştürülmüş → bağlamsal değerlendirme sınırlı.
- **Şirkete uyarlama:** `rules/` altına iç güvenli kodlama standardınızı ve yasaklı kütüphane listenizi ekleyin.

### 18. OWASP Agentic Skills Top 10 (AST10)
**Karar:** Rehber / çerçeve · **Öncelik:** P1 · **Kategori:** Güvenlik ve yönetişim · **Link:** https://owasp.org/www-project-agentic-skills-top-10/

- **Ne işe yarar:** Skill katmanına özgü 10 kritik risk (kötü amaçlı skill, tedarik zinciri, aşırı yetki … yönetişim eksikliği, platformlar arası yeniden kullanım) ve kontrol listesi.
- **Kullanım senaryoları:** İç skill inceleme kapısının kontrol listesi; bilgi güvenliği ve iç denetimle ortak dil.
- **Avantajlar:** OWASP projesi; kontrol listesi ve gerçek olay örnekleri hazır.
- **Dezavantajlar / riskler:** İnkübatör aşamasında (v0.5, Haziran 2026) → maddeler değişebilir.
- **Şirkete uyarlama:** AST10 maddelerini iç risk sınıflandırmanıza eşleyip skill inceleme formuna dönüştürün.

### 19. Cisco AI Defense skill-scanner
**Karar:** Altyapı / araç · **Öncelik:** P1 · **Kategori:** Güvenlik · **Link:** https://github.com/cisco-ai-defense/skill-scanner

- **Ne işe yarar:** Skill paketlerinde prompt injection, veri sızdırma ve kötü amaçlı kod kalıplarını arar: YAML + YARA imzaları, LLM-as-judge ve davranışsal dataflow analizi; skill'ler arası çakışma kontrolü.
- **Kullanım senaryoları:** CI'da her skill PR'ında otomatik tarama; dış kaynaktan alınan skill'lerin ön elemesi.
- **Avantajlar:** Açık kaynak, pip ile kurulur, kurum içinde çalıştırılabilir; LLM analizörü isteğe bağlı.
- **Dezavantajlar / riskler:** Trail of Bits araştırmacıları bu tarayıcıyı ve diğer marketplace tarayıcılarını atlatabildi → tek savunma olamaz, yalnızca ön eleme.
- **Şirkete uyarlama:** LLM analizörünü iç modelinize bağlamayı deneyin (desteği doğrulayın); sonuçları inceleme kapısına girdi olarak kullanın, karar insanda kalsın.

### 20. Snyk Agent Scan (dikkatli kullanım)
**Karar:** Altyapı / araç · **Öncelik:** P3 · **Kategori:** Güvenlik · **Link:** https://github.com/snyk/agent-scan

- **Ne işe yarar:** Makinedeki ajanları, MCP sunucularını ve skill'leri keşfedip prompt injection, tool poisoning ve zararlı yük açısından tarar.
- **Kullanım senaryoları:** Geliştirici makinelerindeki ajan tedarik zincirinin envanteri; dış skill'lerin hızlı kontrolü.
- **Avantajlar:** Otomatik keşif; CI entegrasyonu; ToxicSkills araştırmasını yapan ekibin aracı.
- **Dezavantajlar / riskler:** Tarama sırasında skill'ler, ajan uygulamaları, araç adları ve açıklamaları Snyk'e gönderiliyor → banka veri politikası açısından onay gerekir. Trail of Bits'in atlattığı tarayıcılardan biri.
- **Şirkete uyarlama:** Yalnızca dış kaynaklı, gizli bilgi içermeyen skill'lerde ve bilgi güvenliği onayıyla kullanın; iç skill'ler için kurum içinde çalışan araçları tercih edin.

### 21. anthropics/financial-services
**Karar:** Uyarla · **Öncelik:** P2 · **Kategori:** Bankacılık alanı · **Link:** https://github.com/anthropics/financial-services

- **Ne işe yarar:** Finansal hizmetler için referans ajanlar, skill'ler ve konektörler: KYC Screener (onboarding dokümanı ayrıştırma, kural motoru, eksik tespiti), GL Reconciler (mutabakat farkı ve kök neden), compliance pre-check akışı, modelleme / analiz skill'leri.
- **Kullanım senaryoları:** Operasyon ve uyum ekipleri için ajan prototipleri; KYC ve mutabakat süreçlerinde insan onaylı ajan tasarımına mimari referans.
- **Avantajlar:** Apache 2.0. Tüm çıktılar insan onayına hazırlanır; ajanlar işlem yürütmez, deftere kayıt atmaz, onboarding onaylamaz → banka risk iştahına uygun tasarım ilkesi.
- **Dezavantajlar / riskler:** Ağırlıkla yatırım bankacılığı, PE ve varlık yönetimi odaklı; Claude plugin / Managed Agent yapısında; veri konektörleri dış abonelik gerektirebilir.
- **Şirkete uyarlama:** KYC kural tablosunu yerel mevzuat ve iç politikalarınıza göre yeniden yazın; konektörleri iç sistem MCP'lerinizle değiştirin; Copilot SDK'da yeniden kurgulayın.

### 22. Awesome GitHub Copilot (github/awesome-copilot)
**Karar:** Uyarla · **Öncelik:** P2 · **Kategori:** Koleksiyon · **Link:** https://github.com/github/awesome-copilot

- **Ne işe yarar:** Copilot için topluluk ajanları, skill'leri, instruction'ları, hook'ları ve plugin'leri. Örnek: ADR Generator, Specification, Implementation Plan, dil bazlı MCP Server Expert ajanları, Trojan Skill Hunter, Agent Governance Reviewer, Copilot SDK instruction'ları.
- **Kullanım senaryoları:** Mimari karar kayıtları (ADR), gereksinim ve plan şablonları, MCP sunucusu geliştirme ajanları, skill / MCP katkılarını injection açısından denetleyen ajan.
- **Avantajlar:** GitHub'ın barındırdığı merkezi koleksiyon; Copilot ile doğrudan uyumlu; `llms.txt` ile ajanlar tarafından taranabilir.
- **Dezavantajlar / riskler:** Topluluk katkıları → kalite ve güvenlik değişken; öğelerin çoğu skill değil ajan / instruction formatında.
- **Şirkete uyarlama:** Beğendiklerinizi fork'layıp iç repoya alın, inceleme kapısından geçirin, `apm.yml` ile sürümü sabitleyin.

### 23. Anthropic resmi Claude Code plugin'leri: feature-dev, code-review, pr-review-toolkit, security-guidance, plugin-dev
**Karar:** Uyarla · **Öncelik:** P3 · **Kategori:** Uçtan uca geliştirme metodolojisi · **Link:** https://github.com/anthropics/claude-plugins-official

- **Ne işe yarar:** Keşif → mimari → uygulama → inceleme ajanlı özellik geliştirme akışı; çoklu ajanlı PR incelemesi; güvenlik hook'ları (komut enjeksiyonu, XSS uyarıları); plugin / skill geliştirme kiti.
- **Kullanım senaryoları:** Claude'a geçiş pilotunda hazır akış; bugün Copilot'ta kendi akışınızı tasarlarken referans.
- **Avantajlar:** Anthropic bakımlı; ajan + hook + skill birlikteliğinin iyi örnekleri.
- **Dezavantajlar / riskler:** Claude Code'a özgü komut / hook / ajan yapısı → Copilot'a birebir taşınmaz, yalnızca skill kısımları taşınabilir.
- **Şirkete uyarlama:** Kalıpları (paralel inceleme ajanları, hook ile güvenlik uyarısı) Copilot SDK hook'ları ve custom agent'larla yeniden kurun.

### 33. gstack (garrytan/gstack)
**Karar:** Uyarla · **Öncelik:** P2 · **Kategori:** Uçtan uca geliştirme metodolojisi · **Link:** https://github.com/garrytan/gstack

- **Ne işe yarar:** Ajanın yazdığı kodu planlama, inceleme, test ve yayınlama skill seti: `/office-hours` (fikri sorgulayıp tasarım dokümanı yazar), `/autoplan` ve `/plan-eng-review` (mimari, veri akışı, uç durumlar, test planı), `/review` (CI'dan geçip prod'da bozulan hataları arar), `/qa` (site, API, CLI testi + regresyon testi), `/gstack-ship` (test + çoklu inceleme paneli + PR), `/careful` ve `/guard` (yıkıcı komut uyarısı).
- **Kullanım senaryoları:** Plan → inceleme → QA → PR akışını komut zincirine bağlamak; yayın öncesi çoklu inceleme paneli; yıkıcı komut koruması fikrini kendi hook'larınıza almak.
- **Avantajlar:** MIT; telemetri varsayılan kapalı; yıkıcı komut koruması PreToolUse hook'u olarak geliyor; kendi ölçümlerinde çoklu inceleme panelinin tek incelemeden daha çok hata yakaladığını raporluyor (kendi verisi, çekinceli).
- **Dezavantajlar / riskler:** Claude Code ve Codex odaklı, GitHub Copilot desteği belirtilmemiş; Bun gerektirir; güncelleme kontrolü ve ikinci model incelemesi varsayılan açık → ikinci model incelemesi kodu Codex / Claude'a gönderir, banka ortamında kapatılmalı; `~/.claude/settings.json`'a hook ekler; 62 skill ile kalabalık.
- **Şirkete uyarlama:** Doğrudan kurmak yerine fork'layın; ikinci model incelemesini ve güncelleme kontrolünü kapatın; `/review`, `/qa` ve `/careful` kalıplarını Copilot SDK custom agent + hook olarak yeniden yazın.

### 34. Matt Pocock Skills (mattpocock/skills)
**Karar:** Doğrudan kullan · **Öncelik:** P1 · **Kategori:** Uçtan uca geliştirme metodolojisi · **Link:** https://github.com/mattpocock/skills

- **Ne işe yarar:** Mühendislik ve verimlilik skill'leri: grill-me / grilling (plan netleşene kadar sorgulama), to-spec ve to-tickets (konuşmadan spec ve bağımlılıklı ticket), implement / implement-spec (TDD + code-review ile uygulama, paralel alt-ajan), tdd, diagnosing-bugs, code-review, domain-modeling (glossary + ADR), handoff, writing-for-agents.
- **Kullanım senaryoları:** Gereksinim netleştirme; spec → ticket → uygulama hattı; ADR ve glossary üretimi; ajanlar arası devir (handoff); ekipte AGENTS.md ve skill yazımı için writing-for-agents.
- **Avantajlar:** MIT; GitHub Copilot CLI ve VS Code için resmi plugin kurulumu var → mevcut stack'inize en uyumlu dış kaynaklardan biri; küçük ve odaklı skill'ler.
- **Dezavantajlar / riskler:** to-spec / to-tickets bir issue tracker'a yayınlar → iç araca bağlanmalı; otomatik güncellenen plugin kurulumu kontrolsüz değişiklik riski; tek yöntemle kurulmalı (iki yöntem skill'leri çiftler).
- **Şirkete uyarlama:** Otomatik güncellenen plugin yerine fork + sürüm sabitleme; setup-matt-pocock-skills ile iç issue tracker'a bağlayın; writing-for-agents'ı iç skill standardınıza referans yapın.

### 35. ECC – Everything Claude Code (affaan-m/ECC)
**Karar:** Uyarla · **Öncelik:** P3 · **Kategori:** Koleksiyon · **Link:** https://github.com/affaan-m/ECC

- **Ne işe yarar:** Planlama, test, inceleme, hafıza ve iş akışı ekleyen büyük ajan harness paketi: 72 ajan, 328 skill, hook'lar, dile göre isteğe bağlı kurallar; AgentShield ile prompt, hook, MCP config, izin ve secret taraması.
- **Kullanım senaryoları:** Belirli skill'leri (güvenlik, TDD, araştırma vb.) seçip almak; AgentShield'ı ajan konfigürasyonlarınızın denetiminde değerlendirmek.
- **Avantajlar:** MIT; çok geniş kapsam; tanılama verisini otomatik yüklemediğini belirtiyor; Copilot için de sınırlı bir adaptör var.
- **Dezavantajlar / riskler:** Copilot dahil Claude dışı harness'larda özellikler kısıtlı; hook'lar kod çalıştırır; bazı özellikler ağ çağrısı yapar (npx ile başlayan MCP'ler; `/astra-review` diff'i Codex CLI üzerinden OpenAI'ye gönderir); README sahte kopyaların zararlı yazılım içerebileceği uyarısı veriyor; 328 skill "az ve odaklı" ilkesine ters.
- **Şirkete uyarlama:** Toplu kurulum yapmayın; yalnızca gereken birkaç skill'i fork'layıp inceleme kapısından geçirin; hook'ları kapalı kurun; ağ çağrısı yapan komutları devre dışı bırakın.

### 36. UI UX Pro Max (nextlevelbuilder/ui-ux-pro-max-skill)
**Karar:** Doğrudan kullan · **Öncelik:** P3 · **Kategori:** Tasarım / frontend · **Link:** https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

- **Ne işe yarar:** Ürün tanımından tasarım sistemi önerisi üretir (stil, renk, tipografi, efekt, anti-pattern, teslim öncesi kontrol listesi): 80 stil, 194 renk paleti, 74 font eşleşmesi, 141 UX kuralı, 22 tech stack; BM25 ile arama yapan Python script'leri.
- **Kullanım senaryoları:** İç araçlar, ajan arayüzleri, demo ve PoC ekranları ile dashboard'ların hızlı ve tutarlı tasarımı.
- **Avantajlar:** MIT; Copilot `.github/skills` üzerinden destekleniyor; arama script'leri ağ çağrısı yapmıyor → kapalı ağa uygun.
- **Dezavantajlar / riskler:** Python 3 gerekir; kurumsal tasarım sisteminizi bilmez; npm CLI proje / home dizinine dosya yazar; ücretli Premium katmanı tanıtılıyor.
- **Şirkete uyarlama:** Banka kurumsal kimliği (renk, font, bileşen) varsa onu ana kaynak yapın, bu skill'i iç araçlar için kullanın; CLI yerine dosyaları doğrudan iç repoya alın.

---

## 3. Sıfırdan yazılması önerilen skill'ler

### 24. kurumsal-mcp-sunucu-sablonu
**Karar:** Sıfırdan yaz · **Öncelik:** P1 · **Kategori:** MCP ve ajan geliştirme · **Temel:** mcp-builder

- **Ne işe yarar:** mcp-builder'ın üstüne şirket kurallarını ekleyen iskelet: kimlik doğrulama ve yetki modeli, araç bazında en az yetki, denetim kaydı (kim, hangi araç, hangi parametre), PII maskeleme, hata / zaman aşımı politikası, iç MCP kataloğuna kayıt.
- **Kullanım senaryoları:** Her yeni MCP sunucusunu kısa sürede güvenlik onayına hazır hale getirmek; ekipler arası tutarlılık.
- **Avantajlar:** Güvenlik incelemelerinde tekrar eden bulguları baştan önler; onay süresini kısaltır.
- **Dezavantajlar / riskler:** İlk kurulumda bilgi güvenliği ve mimari ekipleriyle mutabakat gerekir; şablonun bakımı net sahiplik ister.
- **Nasıl kurulur:** `scripts/` altında proje iskeleti üreten script, `references/` altında auth ve loglama kalıpları, `evals/` altında "güvensiz araç tanımını yakalama" testleri.

### 25. skill-guvenlik-inceleme-kapisi
**Karar:** Sıfırdan yaz · **Öncelik:** P1 · **Kategori:** Güvenlik ve yönetişim · **Temel:** Anthropic enterprise rehberi + OWASP AST10

- **Ne işe yarar:** Bir skill PR'ını inceler: tüm dosyaları (gizli dosyalar, binary, bytecode dahil) listeler; ağ çağrısı, komut, gömülü kimlik bilgisi, klasör dışı erişim gibi risk göstergelerini işaretler; Cisco tarayıcıyı çalıştırır; AST10 kontrol listesine göre rapor üretir.
- **Kullanım senaryoları:** İç ve dış tüm skill'ler için zorunlu inceleme; yazar ile inceleyenin farklı kişi olması (görevler ayrılığı).
- **Avantajlar:** Anthropic'in kurumsal kontrol listesini ve OWASP AST10'u otomatikleştirir; iç denetime kanıt üretir.
- **Dezavantajlar / riskler:** Otomasyon nihai karar değildir; tarayıcılar atlatılabildiği için insan incelemesi şart kalır.
- **Nasıl kurulur:** Rapor şablonunu iç risk formatınıza göre yazın; "yüksek risk" bulgusunda merge'i bloklayan CI kontrolü ekleyin.

### 26. skill-eval-harness (yerel modellerle)
**Karar:** Sıfırdan yaz · **Öncelik:** P1 · **Kategori:** Skill yazma ve kalite · **Temel:** SkillsBench, NVIDIA SkillEvaluator

- **Ne işe yarar:** Her skill için tetiklenmeli / tetiklenmemeli / belirsiz test sorguları ve görev setini, skill'li ve skill'siz olarak kullandığınız tüm modellerde (yerel LLM'ler dahil) koşup farkı raporlar.
- **Kullanım senaryoları:** Skill yayın kapısı; model yükseltmelerinde regresyon testi; hangi skill'in gerçekten fayda sağladığını ölçmek.
- **Avantajlar:** SkillsBench'e göre küratörlü skill'ler ortalama başarıyı artırıyor ama bazı görevlerde düşürüyor → ölçmeden yayınlamamak için somut gerekçe.
- **Dezavantajlar / riskler:** Görev seti ve doğrulayıcı hazırlamak emek ister; stokastik sonuçlar için tekrar sayısı gerekir.
- **Nasıl kurulur:** Copilot SDK + BYOK ile iç vLLM / Ollama uç noktalarına bağlanan küçük bir runner; NVIDIA `evals.json` formatını benimseyin.

### 27. veri-siniflandirma-ve-model-yonlendirme
**Karar:** Sıfırdan yaz · **Öncelik:** P1 · **Kategori:** Güvenlik ve yönetişim

- **Ne işe yarar:** Ajan bir dosya / veriyi bağlama eklemeden önce veri sınıfını belirler (müşteri verisi, kişisel veri, gizli, genel), gerekirse maskeler ve hangi modelin (yerel / onaylı bulut) kullanılabileceğine dair kuralları uygular.
- **Kullanım senaryoları:** Yerel LLM ile ileride Claude / bulut modellerinin bir arada olacağı hibrit yapıda veri sızıntısını önlemek.
- **Avantajlar:** KVKK ve iç bilgi güvenliği politikalarını ajan davranışına gömer; Claude'a geçiş kararında ön koşul olur.
- **Dezavantajlar / riskler:** Skill tek başına teknik kontrol değildir; LLM gateway / DLP seviyesinde zorlayıcı kontrolle birlikte kullanılmalı.
- **Nasıl kurulur:** Sınıflandırma kurallarını `references/`, maskeleme script'ini `scripts/` altına koyun; aynı kuralları gateway'de de uygulayın.

### 28. ic-sdk-ve-api-rehberi (her iç platform için bir skill)
**Karar:** Sıfırdan yaz · **Öncelik:** P2 · **Kategori:** MCP ve ajan geliştirme

- **Ne işe yarar:** Kurum içi SDK'lar, ortak kütüphaneler ve iç API'ler için kurulum, kimlik doğrulama, doğru kullanım kalıpları ve sık yapılan hatalar; "önce güncel iç dokümana bak" kuralı.
- **Kullanım senaryoları:** Ajanların iç kütüphaneleri yanlış veya eski kalıpla kullanmasını azaltmak; yeni ekip üyelerinin hızlanması.
- **Avantajlar:** Modelin bilmediği tek şey sizin iç bilginiz → skill'in en yüksek getiri sağladığı alan. agentskills.io da gerçek runbook ve olay kayıtlarından türetilen skill'lerin genel rehberlerden daha iyi çalıştığını belirtiyor.
- **Dezavantajlar / riskler:** İç SDK değiştikçe güncellenmesi gerekir → sahiplik ve sürüm takibi şart.
- **Nasıl kurulur:** Microsoft skill-creator bölüm sırasını şablon alın; iç dokümantasyon MCP'si ile "canlı doküman" adımı ekleyin.

### 29. uretim-degisiklik-paketi (change request)
**Karar:** Sıfırdan yaz · **Öncelik:** P2 · **Kategori:** Uçtan uca geliştirme metodolojisi

- **Ne işe yarar:** PR / release'ten değişiklik yönetimi paketini üretir: etki ve risk analizi, geri dönüş (rollback) planı, test kanıtları, onaycılar, bağımlı sistemler.
- **Kullanım senaryoları:** Değişiklik kurulu (CAB) süreçlerini hızlandırmak; ajanla üretilen değişikliklerin denetlenebilir kaydı.
- **Avantajlar:** Teslim sürecinde en çok zaman alan dokümantasyon adımını standartlaştırır.
- **Dezavantajlar / riskler:** Şirket şablonuna sıkı bağlı; risk analizinin insan tarafından kontrolü gerekir.
- **Nasıl kurulur:** Kurum şablonunu `assets/` altına koyun; ITSM / Jira MCP'niz varsa taslağı oraya yazdırın (göndermeden önce onay adımıyla).

### 30. ai-uretim-izlenebilirlik-kaydi
**Karar:** Sıfırdan yaz · **Öncelik:** P2 · **Kategori:** Güvenlik ve yönetişim

- **Ne işe yarar:** Ajanla üretilen değişiklikler için hangi ajan, model (ve sürümü), skill sürümleri ve MCP araçlarının kullanıldığını PR açıklamasına / denetim kaydına yazar.
- **Kullanım senaryoları:** İç denetim ve model risk yönetimi soruları; olay incelemesinde "bu kodu hangi kurulum üretti" sorusu.
- **Avantajlar:** Anthropic da skill kullanımı için uygulama seviyesinde loglama öneriyor; bu skill bunun geliştirici tarafı.
- **Dezavantajlar / riskler:** Ajanın kendini doğru raporlaması garanti değil → değerleri mümkünse SDK / hook seviyesinde otomatik toplayın.
- **Nasıl kurulur:** Copilot SDK hook'larıyla oturum metaverisini toplayın; skill yalnızca formatlasın.

### 31. yerel-llm-servis-runbook
**Karar:** Sıfırdan yaz · **Öncelik:** P3 · **Kategori:** Altyapı

- **Ne işe yarar:** Yerel model sunucularınızda (vLLM / Ollama vb.) yeni model devreye alma, sürüm yükseltme, smoke test, kapasite kontrolü ve skill eval regresyonunu tetikleme adımları.
- **Kullanım senaryoları:** Yeni açık model çıktığında hızlı ve güvenli deneme; platform ekibinin tekrar eden operasyonu.
- **Avantajlar:** Tekrarlayan ve hataya açık bir operasyonu standartlaştırır; skill-eval-harness ile birleşince model seçimi veriye dayanır.
- **Dezavantajlar / riskler:** Altyapı komutu çalıştırdığı için yüksek riskli skill sınıfında → sıkı izin (`allowed-tools`) ve onay adımları gerekir.
- **Nasıl kurulur:** Yalnızca test ortamında çalışacak şekilde sınırlayın; prod değişikliklerini change paketi skill'ine devredin.

### 32. teknoloji-radari (haftalık)
**Karar:** Sıfırdan yaz · **Öncelik:** P2 · **Kategori:** Kendini güncel tutma

- **Ne işe yarar:** Takip ettiğiniz kaynakların (Copilot SDK changelog, MCP spesifikasyonu, agentskills.io, OWASP, seçili repolar) değişikliklerini tarayıp "bize etkisi ne, ne yapmalı" özeti çıkarır.
- **Kullanım senaryoları:** Yeni teknolojileri işe katma sorumluluğunuz; ekibe haftalık bülten; yeni aracı pilot adayına çevirmek.
- **Avantajlar:** Dağınık takibi tek formata indirir; karar odaklı çıktı üretir.
- **Dezavantajlar / riskler:** Dış web erişimi gerektirir → kapalı ağda yalnızca izinli kaynaklar / proxy üzerinden; dış içerikteki talimatlara karşı prompt injection riski.
- **Nasıl kurulur:** Kaynak listesini ve değerlendirme kriterlerini (güvenlik, lisans, on-prem uygunluk) `references/` altına koyun; çıktıyı iç wiki'ye taslak olarak yazdırın.

---

## 4. Benimseme yol haritası

| Adım | Ne yapılır | Araç / kaynak | Neden (kanıt) | Kaynak |
| --- | --- | --- | --- | --- |
| **1. İç skill standardı** | Format, isimlendirme, description kalıbı (ne + ne zaman), SKILL.md < 500 satır, zorunlu metadata (sahip, sürüm, veri sınıfı, risk), zorunlu `evals/` klasörü. Skill'leri `.github/skills` altında tutun. | agentskills.io spesifikasyonu; Anthropic skill authoring best practices | Copilot `.github/skills`, `.claude/skills` ve `.agents/skills` klasörlerini okuyor; Claude'a geçişte yeniden yazım gerekmez. Spesifikasyon SKILL.md için 500 satır / 5.000 token altını öneriyor. | [agentskills.io best practices](https://agentskills.io/skill-creation/best-practices) |
| **2. İç skill deposu ve dağıtım** | Tek iç git deposu, CODEOWNERS, imzalı commit; projelere APM manifest + lockfile ile sürümü sabitlenmiş kurulum; prod'da yalnızca onaylı sürüm. | Microsoft APM; gh skill (yalnızca iç kaynak) | Anthropic: Git tek doğru kaynak olmalı, prod'da sürüm sabitlenmeli, incelenen skill'in checksum'ı dağıtımda doğrulanmalı, son sağlam sürüm geri dönüş için saklanmalı. | [Anthropic – Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise) |
| **3. Dış skill alma politikası** | Public marketplace'ten doğrudan kurulum yok. Akış: fork → tam paket incelemesi (gizli dosya, binary, bytecode dahil) → iç depoya al → sürümü sabitle. | skill-guvenlik-inceleme-kapisi (yeni) | Snyk 3.984 skill'i taradı: %13,4'ünde en az bir kritik sorun, 76 doğrulanmış kötü amaçlı yük. Trail of Bits, marketplace tarayıcılarını kısa sürede atlattı ve kurum yönetimli marketplace önerdi. | [Trail of Bits – skill distribution](https://blog.trailofbits.com/2026/06/03/the-sorry-state-of-skill-distribution/) |
| **4. Güvenlik inceleme kapısı** | Kontrol listesi + OWASP AST10 + kurum içinde çalışan tarayıcı; yazar kendi skill'ini onaylamaz (görevler ayrılığı); ağ çağrısı, script, MCP referansı yüksek risk sayılır. | Cisco skill-scanner; OWASP AST10; Anthropic enterprise checklist | Anthropic'in listesi script, ağ çağrısı, MCP aracı referansı ve gömülü kimlik bilgisini yüksek risk göstergesi sayıyor; tarayıcı sonuçları manuel incelemenin yerini tutmuyor. | [OWASP AST10](https://owasp.org/www-project-agentic-skills-top-10/) |
| **5. Değerlendirme kapısı** | Her skill için en az 3–5 sorgu (tetiklenmeli / tetiklenmemeli / belirsiz) + görev seti; kullandığınız tüm modellerde (yerel dahil) skill'li ve skill'siz koşum; fark yoksa yayınlamayın. | skill-eval-harness (yeni); NVIDIA SkillEvaluator | SkillsBench: küratörlü skill'ler ortalama başarıyı belirgin artırıyor ama görevlerin bir kısmında düşürüyor; modelin kendi yazdığı skill'ler ortalamada fayda sağlamıyor → insan küratörlüğü ve ölçüm şart. | [SkillsBench (arXiv)](https://arxiv.org/abs/2602.12670) |
| **6. Az ve odaklı başla** | Rol bazlı küçük paketler (ör. MCP geliştirici, güvenlik incelemesi, platform); 2–3 modüllü odaklı skill'ler; tetikleme isabeti düşerse yeni skill eklemeyi durdur. | Rol bazlı APM paketleri | SkillsBench: odaklı skill'ler kapsamlı dokümantasyondan daha iyi; skill'li küçük modeller skill'siz büyük modellere yetişebiliyor → yerel LLM stratejiniz için önemli. | [SkillsBench (arXiv)](https://arxiv.org/abs/2602.12670) |
| **7. 30 günlük pilot** | P1 skill'lerle 1–2 projede deneme. Metrikler: teslim süresi, PR inceleme tur sayısı, güvenlik bulgusu sayısı, skill'li/skill'siz başarı farkı. | Superpowers veya Spec Kit + mcp-builder + semgrep code-security | Kararı kanıta dayandırmak; yönetime sayısal sonuç sunmak. | — |
| **8. Yaşam döngüsü ve izleme** | Hangi skill'in hangi oturumda yüklendiğini loglayın; model değişiminde eval'leri yeniden koşun; başarısız skill'leri emekliye ayırın. | Copilot SDK hook'ları; ai-uretim-izlenebilirlik-kaydi (yeni) | Anthropic: kullanım analitiği uygulama seviyesinde loglanmalı, eval'ler periyodik tekrarlanmalı, sürekli başarısız skill'ler kaldırılmalı. | [Anthropic – Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise) |
| **9. Claude geçişine hazırlık** | Skill'leri platformdan bağımsız tutun; Copilot'a özgü (custom agent, hook) ve Claude'a özgü (plugin, hook) parçaları ayrı klasörlerde yönetin; veri sınıflandırma skill'i ve gateway kurallarını geçişten önce devreye alın. | Agent Skills standardı; APM (çoklu harness) | Standart 70+ platformda destekleniyor ve Linux Foundation altında tarafsız yönetiliyor → geçişte skill yatırımınız korunur. | [Anthropic – AAIF bağışı](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) |

---

## 5. Önemli notlar

- **Lisans:** Trail of Bits skill'leri CC BY-SA 4.0; Anthropic'in docx / xlsx / pptx / pdf skill'leri "source-available" (tam açık kaynak değil). Kurum içinde değiştirip dağıtmadan önce hukuk birimine danışın.
- **Veri paylaşımı:** Snyk Agent Scan, tarama sırasında skill içeriklerini ve araç açıklamalarını Snyk ile paylaşır; bilgi güvenliği onayı olmadan iç skill'lerde kullanmayın.
- **Tarayıcılar tek savunma değildir:** Trail of Bits, ClawHub, Cisco ve skills.sh tarayıcılarını atlatabildi. Kurum yönetimli marketplace, sürüm sabitleme ve insan incelemesi esas kontrol olmalı.

## 6. Kaynaklar

- [Agent Skills spesifikasyonu](https://agentskills.io/specification)
- [Anthropic – Agent Skills'in AAIF'e bağışlanması](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation)
- [GitHub Docs – Copilot SDK ile skill kullanımı](https://docs.github.com/en/copilot/how-tos/copilot-sdk/features/skills)
- [GitHub Docs – Copilot SDK BYOK](https://docs.github.com/en/copilot/how-tos/copilot-sdk/authenticate-copilot-sdk/bring-your-own-key)
- [Anthropic – Skills for enterprise](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- [Anthropic – Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)
- [Trail of Bits – The sorry state of skill distribution](https://blog.trailofbits.com/2026/06/03/the-sorry-state-of-skill-distribution/)
- [Snyk – ToxicSkills araştırması](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub)
- [SkillsBench (arXiv 2602.12670)](https://arxiv.org/abs/2602.12670)
- [OWASP Agentic Skills Top 10](https://owasp.org/www-project-agentic-skills-top-10/)
- [NVIDIA – Evaluating Agent Skills](https://docs.nvidia.com/skills/evaluating-agent-skills)
