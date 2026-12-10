# Luys-ind-pendant
import 'package:flutter/material.dart';

void main() => runApp(const IndependantApp());

class IndependantApp extends StatelessWidget {
  const IndependantApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Espace indépendant',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        useMaterial3: true,
        colorScheme: ColorScheme.fromSeed(
          seedColor: const Color(0xFF1F4E5F), // bleu pétrole
          secondary: const Color(0xFFE0A030), // ocre
        ),
      ),
      home: const HomeScreen(),
    );
  }
}

/// Description d'un onglet : libellé, icônes et contenu.
class _TabItem {
  final String label;
  final IconData icon;
  final IconData selectedIcon;
  final Widget page;
  const _TabItem(this.label, this.icon, this.selectedIcon, this.page);
}

class HomeScreen extends StatefulWidget {
  const HomeScreen({super.key});

  @override
  State<HomeScreen> createState() => _HomeScreenState();
}

class _HomeScreenState extends State<HomeScreen> {
  int _index = 0;

  static const _tabs = <_TabItem>[
    _TabItem('Profil', Icons.person_outline, Icons.person, ProfilTab()),
    _TabItem('Disponibilité', Icons.calendar_month_outlined,
        Icons.calendar_month, DisponibiliteTab()),
    _TabItem('Messages', Icons.chat_bubble_outline, Icons.chat_bubble,
        MessagesTab()),
    _TabItem('Propositions', Icons.description_outlined, Icons.description,
        PropositionsTab()),
    _TabItem('Paramètres', Icons.settings_outlined, Icons.settings,
        ParametresTab()),
  ];

  @override
  Widget build(BuildContext context) {
    final wide = MediaQuery.of(context).size.width >= 720;
    // IndexedStack conserve l'état de chaque onglet quand on change.
    final body = IndexedStack(
      index: _index,
      children: _tabs.map((t) => t.page).toList(),
    );

    return Scaffold(
      appBar: AppBar(title: Text(_tabs[_index].label)),
      body: wide
          ? Row(
              children: [
                NavigationRail(
                  selectedIndex: _index,
                  onDestinationSelected: (i) => setState(() => _index = i),
                  labelType: NavigationRailLabelType.all,
                  destinations: [
                    for (final t in _tabs)
                      NavigationRailDestination(
                        icon: Icon(t.icon),
                        selectedIcon: Icon(t.selectedIcon),
                        label: Text(t.label),
                      ),
                  ],
                ),
                const VerticalDivider(width: 1),
                Expanded(child: body),
              ],
            )
          : body,
      bottomNavigationBar: wide
          ? null
          : NavigationBar(
              selectedIndex: _index,
              onDestinationSelected: (i) => setState(() => _index = i),
              destinations: [
                for (final t in _tabs)
                  NavigationDestination(
                    icon: Icon(t.icon),
                    selectedIcon: Icon(t.selectedIcon),
                    label: t.label,
                  ),
              ],
            ),
    );
  }
}

/// Limite la largeur du contenu pour rester lisible sur le web.
class _Page extends StatelessWidget {
  final Widget child;
  const _Page({required this.child});

  @override
  Widget build(BuildContext context) => Align(
        alignment: Alignment.topCenter,
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 720),
          child: child,
        ),
      );
}

// ───────────────────────── 1) Profil indépendant ─────────────────────────

class ProfilTab extends StatelessWidget {
  const ProfilTab({super.key});

  @override
  Widget build(BuildContext context) {
    final text = Theme.of(context).textTheme;
    final skills = ['Flutter', 'Dart', 'UI/UX', 'Firebase', 'API REST'];

    return _Page(
      child: ListView(
        padding: const EdgeInsets.all(20),
        children: [
          Row(
            children: [
              const CircleAvatar(radius: 40, child: Text('SM', style: TextStyle(fontSize: 24))),
              const SizedBox(width: 16),
              Expanded(
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Text('Sarah Martin', style: text.headlineSmall),
                    Text('Développeuse mobile freelance', style: text.bodyMedium),
                    const SizedBox(height: 4),
                    const Row(children: [
                      Icon(Icons.star, size: 16, color: Color(0xFFE0A030)),
                      SizedBox(width: 4),
                      Text('4,9 · 32 missions'),
                    ]),
                  ],
                ),
              ),
            ],
          ),
          const SizedBox(height: 24),
          Text('À propos', style: text.titleMedium),
          const SizedBox(height: 8),
          const Text(
            'Je conçois et développe des applications mobiles et web avec '
            'Flutter, de la maquette à la mise en ligne.',
          ),
          const SizedBox(height: 24),
          Text('Compétences', style: text.titleMedium),
          const SizedBox(height: 8),
          Wrap(
            spacing: 8,
            runSpacing: 8,
            children: [for (final s in skills) Chip(label: Text(s))],
          ),
          const SizedBox(height: 24),
          const Card(
            child: ListTile(
              leading: Icon(Icons.payments_outlined),
              title: Text('Taux journalier'),
              trailing: Text('450 €'),
            ),
          ),
          const SizedBox(height: 16),
          FilledButton.icon(
            onPressed: () {},
            icon: const Icon(Icons.edit),
            label: const Text('Modifier mon profil'),
          ),
        ],
      ),
    );
  }
}

// ───────────────────────── 2) Disponibilité ─────────────────────────

class DisponibiliteTab extends StatefulWidget {
  const DisponibiliteTab({super.key});

  @override
  State<DisponibiliteTab> createState() => _DisponibiliteTabState();
}

class _DisponibiliteTabState extends State<DisponibiliteTab> {
  final Map<String, bool> _jours = {
    'Lundi': true,
    'Mardi': true,
    'Mercredi': true,
    'Jeudi': true,
    'Vendredi': false,
    'Samedi': false,
    'Dimanche': false,
  };
  bool _disponible = true;

  @override
  Widget build(BuildContext context) {
    return _Page(
      child: ListView(
        padding: const EdgeInsets.all(20),
        children: [
          SwitchListTile(
            title: const Text('Disponible pour de nouvelles missions'),
            value: _disponible,
            onChanged: (v) => setState(() => _disponible = v),
          ),
          const Divider(),
          for (final e in _jours.entries)
            ListTile(
              enabled: _disponible,
              title: Text(e.key),
              subtitle: Text(e.value ? '09:00 – 18:00' : 'Indisponible'),
              trailing: Switch(
                value: e.value,
                onChanged: _disponible
                    ? (v) => setState(() => _jours[e.key] = v)
                    : null,
              ),
              onTap: _disponible && e.value
                  ? () => showTimeRangePicker(context)
                  : null,
            ),
        ],
      ),
    );
  }

  Future<void> showTimeRangePicker(BuildContext context) async {
    final start = await showTimePicker(
      context: context,
      initialTime: const TimeOfDay(hour: 9, minute: 0),
      helpText: 'Heure de début',
    );
    if (start == null || !context.mounted) return;
    await showTimePicker(
      context: context,
      initialTime: const TimeOfDay(hour: 18, minute: 0),
      helpText: 'Heure de fin',
    );
  }
}

// ───────────────────────── 3) Messages privés ─────────────────────────

class MessagesTab extends StatelessWidget {
  const MessagesTab({super.key});

  @override
  Widget build(BuildContext context) {
    const conversations = [
      ('Atelier Lumière', 'Pouvez-vous commencer lundi ?', '10:42', 2),
      ('Julien Dupont', 'Merci pour les maquettes !', 'Hier', 0),
      ('Studio Nord', 'Voici le cahier des charges.', 'Lun.', 1),
    ];

    return _Page(
      child: ListView.separated(
        itemCount: conversations.length,
        separatorBuilder: (_, __) => const Divider(height: 1),
        itemBuilder: (context, i) {
          final (nom, message, heure, nonLus) = conversations[i];
          return ListTile(
            leading: CircleAvatar(child: Text(nom[0])),
            title: Text(nom),
            subtitle: Text(message, maxLines: 1, overflow: TextOverflow.ellipsis),
            trailing: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              crossAxisAlignment: CrossAxisAlignment.end,
              children: [
                Text(heure, style: Theme.of(context).textTheme.bodySmall),
                if (nonLus > 0) Badge(label: Text('$nonLus')),
              ],
            ),
            onTap: () {},
          );
        },
      ),
    );
  }
}

// ───────────────────────── 4) Propositions ─────────────────────────

class PropositionsTab extends StatelessWidget {
  const PropositionsTab({super.key});

  @override
  Widget build(BuildContext context) {
    final text = Theme.of(context).textTheme;
    const propositions = [
      ('Application de réservation', 'Atelier Lumière', '4 500 €', 'En attente'),
      ('Refonte du site vitrine', 'Studio Nord', '2 800 €', 'Acceptée'),
      ('Audit d\'application', 'Julien Dupont', '900 €', 'Refusée'),
    ];

    Color couleur(String statut) => switch (statut) {
          'Acceptée' => Colors.green.shade700,
          'Refusée' => Colors.red.shade700,
          _ => Colors.orange.shade800,
        };

    return _Page(
      child: ListView(
        padding: const EdgeInsets.all(20),
        children: [
          for (final (titre, client, prix, statut) in propositions)
            Card(
              margin: const EdgeInsets.only(bottom: 12),
              child: Padding(
                padding: const EdgeInsets.all(16),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Row(
                      children: [
                        Expanded(child: Text(titre, style: text.titleMedium)),
                        Text(prix, style: text.titleMedium),
                      ],
                    ),
                    const SizedBox(height: 4),
                    Text(client),
                    const SizedBox(height: 12),
                    Row(
                      children: [
                        Text(statut,
                            style: TextStyle(
                                color: couleur(statut),
                                fontWeight: FontWeight.w600)),
                        const Spacer(),
                        if (statut == 'En attente') ...[
                          TextButton(
                              onPressed: () {}, child: const Text('Refuser')),
                          FilledButton(
                              onPressed: () {}, child: const Text('Accepter')),
                        ],
                      ],
                    ),
                  ],
                ),
              ),
            ),
        ],
      ),
    );
  }
}

// ───────────────────────── 5) Paramètres ─────────────────────────

class ParametresTab extends StatefulWidget {
  const ParametresTab({super.key});

  @override
  State<ParametresTab> createState() => _ParametresTabState();
}

class _ParametresTabState extends State<ParametresTab> {
  bool _notifs = true;
  bool _emails = false;
  bool _profilPublic = true;

  @override
  Widget build(BuildContext context) {
    return _Page(
      child: ListView(
        children: [
          const ListTile(
            leading: Icon(Icons.person_outline),
            title: Text('Compte'),
            subtitle: Text('sarah.martin@exemple.fr'),
          ),
          SwitchListTile(
            secondary: const Icon(Icons.notifications_outlined),
            title: const Text('Notifications push'),
            value: _notifs,
            onChanged: (v) => setState(() => _notifs = v),
          ),
          SwitchListTile(
            secondary: const Icon(Icons.email_outlined),
            title: const Text('Résumé par e-mail'),
            value: _emails,
            onChanged: (v) => setState(() => _emails = v),
          ),
          SwitchListTile(
            secondary: const Icon(Icons.visibility_outlined),
            title: const Text('Profil visible par les clients'),
            value: _profilPublic,
            onChanged: (v) => setState(() => _profilPublic = v),
          ),
          const Divider(),
          ListTile(
            leading: const Icon(Icons.lock_outline),
            title: const Text('Changer le mot de passe'),
            onTap: () {},
          ),
          ListTile(
            leading: Icon(Icons.logout, color: Theme.of(context).colorScheme.error),
            title: Text('Se déconnecter',
                style: TextStyle(color: Theme.of(context).colorScheme.error)),
            onTap: () {},
          ),
        ],
      ),
    );
  }
}
