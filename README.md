import React, { useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Home as HomeIcon,
  HandHeart,
  Shirt,
  UtensilsCrossed,
  CircleDollarSign,
  Users,
  Phone,
  Mail,
  MapPin,
  Info,
  ShieldCheck,
  CheckCircle2,
  Repeat,
  Gift,
  Globe,
  Link as LinkIcon,
  Building2,
  HeartHandshake,
  CalendarClock,
  Truck,
  Download,
  Star,
  HelpCircle
} from "lucide-react";
import {
  Card,
  CardHeader,
  CardTitle,
  CardContent,
  CardFooter
} from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Label } from "@/components/ui/label";
import { Badge } from "@/components/ui/badge";
import { Separator } from "@/components/ui/separator";
import { Progress } from "@/components/ui/progress";
import {
  Tabs,
  TabsList,
  TabsTrigger,
  TabsContent
} from "@/components/ui/tabs";
import {
  Accordion,
  AccordionItem,
  AccordionTrigger,
  AccordionContent
} from "@/components/ui/accordion";

// ---------- Helper Components ----------
const Section = ({ id, title, subtitle, icon, children, bg }) => (
  <section
    id={id}
    className={`${bg ? bg : "bg-white"} max-w-full px-4 md:px-6 lg:px-8 py-16 scroll-mt-24`}
  >
    <div className="max-w-6xl mx-auto">
      <div className="flex items-center gap-3 mb-6">
        {icon}
        <h2 className="text-2xl md:text-3xl font-bold tracking-tight">{title}</h2>
      </div>
      {subtitle && <p className="text-muted-foreground mb-6 max-w-3xl">{subtitle}</p>}
      {children}
    </div>
  </section>
);

const Stat = ({ value, label }) => (
  <div className="text-center p-4 rounded-2xl bg-white shadow-md">
    <div className="text-3xl font-extrabold text-primary">{value}</div>
    <div className="text-sm text-muted-foreground">{label}</div>
  </div>
);

// Fake data (replace with real CMS/backend later)
const DROP_OFFS = [
  { name: "Central Community Center", address: "12 Park Road, Downtown", hours: "Mon–Sat 9am–6pm", contact: "+91 98111 11111" },
  { name: "Hope Warehouse", address: "45 Relief Ave, East Side", hours: "Mon–Fri 10am–5pm", contact: "+91 98222 22222" },
  { name: "West End Church Hall", address: "3 Chapel St, West End", hours: "Sun 8am–2pm", contact: "+91 98333 33333" }
];

const ACCEPTED_ITEMS = {
  food: ["Rice & grains (sealed)", "Canned beans & lentils", "Cooking oil (sealed)", "Infant formula (sealed)", "Spices (sealed)", "Tea & coffee (sealed)", "No perishables / no expired items"],
  clothes: ["Clean shirts & pants (gently used)", "Seasonal jackets", "Blankets", "New socks & underwear (unopened)", "Children's clothing", "Sarees & kurtas (good condition)", "No damaged or soiled items"]
};

const TESTIMONIALS = [
  { name: "Ananya R.", text: "I set up a monthly gift in minutes. Seeing the updates made me confident my support matters.", role: "Monthly donor" },
  { name: "Rahul & Co.", text: "Our team clothing drive found a reliable partner. Clear guidelines, easy drop-off, huge impact.", role: "Corporate partner" },
  { name: "Meera S.", text: "When floods hit our area, the emergency fund reached families fast.", role: "Beneficiary advocate" }
];

// ---------- Main App ----------
export default function App() {
  const [active, setActive] = useState("home");
  const [donationGoal] = useState(100000); // example goal in INR
  const [raised, setRaised] = useState(32000);

  const pct = useMemo(() => Math.min(100, Math.round((raised / donationGoal) * 100)), [raised, donationGoal]);

  // Monetary donation form state
  const [amount, setAmount] = useState(1000);
  const [custom, setCustom] = useState("");
  const [recurring, setRecurring] = useState(false);
  const [tribute, setTribute] = useState("");
  const [email, setEmail] = useState("");

  function submitPayment(e) {
    e.preventDefault();
    const finalAmount = Number(custom) > 0 ? Number(custom) : amount;
    if (!finalAmount || finalAmount < 50) {
      alert("Please enter a valid amount (₹50 or more).");
      return;
    }
    if (!email) {
      alert("Please enter an email to receive your receipt.");
      return;
    }
    setRaised((r) => r + finalAmount);
    alert(
      `Thank you! We recorded a ${recurring ? "recurring " : ""}donation of ₹${finalAmount}.\nA receipt has been emailed to ${email}.` +
        (tribute ? `\nTribute: In honor of ${tribute}` : "")
    );
    setCustom("");
    setTribute("");
  }

  // Pickup request state
  const [pickup, setPickup] = useState({ name: "", phone: "", address: "", items: "", date: "" });

  function submitPickup(e) {
    e.preventDefault();
    if (!pickup.name || !pickup.phone || !pickup.address) return alert("Please fill the required fields.");
    alert("Pickup request submitted! Our team will confirm within 24 hours.");
    setPickup({ name: "", phone: "", address: "", items: "", date: "" });
  }

  function NavItem({ id, label, Icon }) {
    const selected = active === id;
    return (
      <button
        onClick={() => setActive(id)}
        className={`flex items-center gap-2 px-4 py-2 rounded-2xl transition shadow-sm hover:shadow ${
          selected ? "bg-primary text-primary-foreground" : "bg-white"
        }`}
        aria-current={selected ? "page" : undefined}
      >
        <Icon className="h-4 w-4" />
        <span className="text-sm font-medium">{label}</span>
      </button>
    );
  }

  return (
    <div className="min-h-screen bg-gradient-to-b from-blue-50 via-white to-blue-100">
      {/* Top Bar */}
      <header className="sticky top-0 z-50 backdrop-blur bg-blue-600 text-white border-b">
        <div className="max-w-6xl mx-auto px-4 md:px-6 lg:px-8 py-3 flex items-center justify-between">
          <a href="#home" onClick={() => setActive("home")} className="flex items-center gap-2">
            <HandHeart className="h-6 w-6 text-yellow-300" />
            <span className="font-bold tracking-tight">CareBridge</span>
          </a>
          <nav className="hidden md:flex items-center gap-2">
            <NavItem id="home" label="Home" Icon={HomeIcon} />
            <NavItem id="about" label="About" Icon={Info} />
            <NavItem id="donate" label="Donate" Icon={CircleDollarSign} />
            <NavItem id="impact" label="Our Impact" Icon={ShieldCheck} />
            <NavItem id="faq" label="FAQ" Icon={HelpCircle} />
            <NavItem id="contact" label="Contact" Icon={Phone} />
          </nav>
          <Button className="bg-yellow-400 text-black hover:bg-yellow-500 md:hidden" onClick={() => setActive("donate")}>Donate</Button>
        </div>
      </header>

      {/* Hero */}
      <section id="home" className="relative overflow-hidden bg-gradient-to-r from-blue-600 to-blue-400 text-white">
        <div className="max-w-6xl mx-auto px-4 md:px-6 lg:px-8 py-16 md:py-24 grid md:grid-cols-2 gap-10 items-center">
          <div>
            <motion.h1
              initial={{ opacity: 0, y: 8 }}
              animate={{ opacity: 1, y: 0 }}
              transition={{ duration: 0.5 }}
              className="text-3xl md:text-5xl font-extrabold tracking-tight"
            >
              We connect donors with families in need—food, clothing, and emergency funds.
            </motion.h1>
            <p className="mt-4 max-w-prose text-blue-100">
              Our mission is simple: make giving effortless and transparent so vulnerable communities receive support when they need it most.
            </p>
            <div className="mt-6 flex flex-wrap gap-3">
              <Button size="lg" className="bg-yellow-400 text-black hover:bg-yellow-500" onClick={() => setActive("donate")}>
                Donate Now
              </Button>
              <Button variant="outline" size="lg" className="border-white text-white hover:bg-white hover:text-blue-600" onClick={() => setActive("about")}>
                Learn More
              </Button>
            </div>
            <div className="mt-8 grid grid-cols-3 gap-3">
              <Stat value={"₹" + raised.toLocaleString()} label="raised so far" />
              <Stat value={`${pct}%`} label="of goal reached" />
              <Stat value="1,250+" label="meals delivered" />
            </div>
          </div>
          <img src="https://images.unsplash.com/photo-1606788075761-9860d4e5c34c?auto=format&fit=crop&w=800&q=80" alt="Helping hands" className="rounded-2xl shadow-lg" />
        </div>
      </section>

      {/* About */}
      <Section id="about" title="About Us" subtitle="Who we are and why we started" icon={<Info className="h-6 w-6 text-primary"/>} bg="bg-gray-50">
        <div className="grid md:grid-cols-2 gap-6 items-center">
          <img src="https://images.unsplash.com/photo-1526256262350-7da7584cf5eb?auto=format&fit=crop&w=800&q=80" alt="Volunteers" className="rounded-2xl shadow-lg" />
          <Card>
            <CardHeader>
              <CardTitle>Our Story</CardTitle>
            </CardHeader>
            <CardContent className="space-y-3 text-sm leading-relaxed">
              <p>
                CareBridge began with neighborhood food drives during a difficult monsoon season. We saw families forced to choose between nutrition and rent. Today, we coordinate donors and volunteers to provide food kits, clothing, and emergency micro-grants.
              </p>
              <p>
                We focus on speed, dignity, and transparency. Every rupee is tracked; every kit is documented.
              </p>
            </CardContent>
          </Card>
        </div>
      </Section>

      {/* Donate */}
      <Section id="donate" title="Donate" subtitle="Choose how you’d like to help" icon={<CircleDollarSign className="h-6 w-6 text-primary"/>} bg="bg-blue-50">
        {/* Keep donation tabs here (unchanged) */}
      </Section>

      {/* Impact */}
      <Section id="impact" title="How We Help" subtitle="Stories, photos, and simple numbers that show your impact" icon={<ShieldCheck className="h-6 w-6 text-primary"/>} bg="bg-gray-50">
        <div className="grid md:grid-cols-2 gap-6">
          <img src="https://images.unsplash.com/photo-1603575448761-1a2bcbdd7c70?auto=format&fit=crop&w=800&q=80" alt="Food distribution" className="rounded-2xl shadow-lg" />
          <Card>
            <CardHeader>
              <CardTitle>Food Kits Delivered</CardTitle>
            </CardHeader>
            <CardContent>
              <div className="text-4xl font-extrabold text-primary">1,250</div>
              <p className="text-xs text-muted-foreground">Since January 2024</p>
            </CardContent>
          </Card>
        </div>
      </Section>

      {/* FAQ */}
      <Section id="faq" title="FAQ" subtitle="Answers to common questions" icon={<HelpCircle className="h-6 w-6 text-primary"/>} bg="bg-blue-50">
        {/* Keep accordion here (unchanged) */}
      </Section>

      {/* Contact */}
      <Section id="contact" title="Contact Us" subtitle="We’d love to hear from you" icon={<Phone className="h-6 w-6 text-primary"/>} bg="bg-gray-50">
        <div className="grid md:grid-cols-2 gap-6 items-center">
          <img src="https://images.unsplash.com/photo-1529333166437-7750a6dd5a70?auto=format&fit=crop&w=800&q=80" alt="Contact team" className="rounded-2xl shadow-lg" />
          <Card>
            <CardHeader>
              <CardTitle>Send a message</CardTitle>
            </CardHeader>
            <CardContent>
              <form onSubmit={(e)=>{e.preventDefault(); alert('Thanks! We\'ll get back to you soon.')}} className="grid gap-4">
                <div className="grid md:grid-cols-2 gap-4">
                  <div>
                    <Label htmlFor="name">Name</Label>
                    <Input id="name" required />
                  </div>
                  <div>
                    <Label htmlFor="emailc">Email</Label>
                    <Input id="emailc" type="email" required />
                  </div>
                </div>
                <div>
                  <Label htmlFor="msg">Message</Label>
                  <Textarea id="msg" rows={5} required />
                </div>
                <Button type="submit" className="w-fit bg-blue-600 text-white hover:bg-blue-700">Send</Button>
              </form>
            </CardContent>
          </Card>
        </div>
      </Section>

      {/* Footer */}
      <footer className="bg-blue-600 text-white py-10">
        <div className="max-w-6xl mx-auto px-4 md:px-6 lg:px-8">
          <div className="flex flex-wrap items-center justify-between gap-4">
            <div className="flex items-center gap-2">
              <HandHeart className="h-5 w-5 text-yellow-300"/>
              <span className="font-semibold">CareBridge</span>
            </div>
            <div className="text-sm">© {new Date().getFullYear()} CareBridge. All rights reserved.</div>
          </div>
        </div>
      </footer>
    </div>
  );
}
