import 'package:flutter/material.dart';

void main() {
  runApp(const AmcApp());
}

class AmcApp extends StatelessWidget {
  const AmcApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Burger Menu',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  void _showMessage(String message) {
    ScaffoldMessenger.of(context)
        .showSnackBar(SnackBar(content: Text(message)));
  }

  void _openUserProfile() => _showMessage('Profile is not available yet');

  @override
  Widget build(BuildContext context) {
    final colors = Theme.of(context).colorScheme;

    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.purple,
        foregroundColor: Colors.white,
        actions: [
          IconButton(
            icon: const Icon(Icons.person_outline),
            onPressed: _openUserProfile,
          ),
        ],
      ),

      drawer: Drawer(
        child: ListView(
          padding: EdgeInsets.zero,
          children: [
            DrawerHeader(
              decoration: BoxDecoration(color: colors.primaryContainer),
              child: const Center(
                child: Text('Burger Menu', style: TextStyle(fontSize: 24)),
              ),
            ),
            ListTile(title: const Text('Black Burger'), onTap: () {}),
            ListTile(title: const Text('Orange Burger'), onTap: () {}),
            ListTile(title: const Text('Purple Burger'), onTap: () {}),
            ListTile(title: const Text('Pink Burger'), onTap: () {}),
            ListTile(title: const Text('Green Burger'), onTap: () {}),
          ],
        ),
      ),

      endDrawer: const Drawer(
        child: SafeArea(
          child: Padding(
            padding: EdgeInsets.all(16),
            child: Column(
              children: [
                Text('Chat', style: TextStyle(fontSize: 24)),
                Divider(),
                Expanded(
                  child: Column(
                    children: [
                      ListTile(
                        leading: CircleAvatar(child: Icon(Icons.smart_toy)),
                        title: Text('Chef AI Bot'),
                        subtitle: Text("What's your order sir?"),
                      ),
                      ListTile(
                        trailing: CircleAvatar(child: Icon(Icons.person)),
                        title: Text('You', textAlign: TextAlign.end),
                        subtitle: Text(
                          "I'll order Black Burger, it looks good",
                          textAlign: TextAlign.end,
                        ),
                      ),
                    ],
                  ),
                ),
                TextField(
                  decoration: InputDecoration(
                    hintText: 'Type a message...',
                    border: OutlineInputBorder(),
                    suffixIcon: Icon(Icons.send),
                  ),
                ),
              ],
            ),
          ),
        ),
      ),

      body: Center(
        child: Container(
          width: 280,
          padding: const EdgeInsets.all(16),
          decoration: BoxDecoration(
            border: Border.all(color: colors.outline),
            borderRadius: BorderRadius.circular(12),
          ),
          child: const Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Row(
                children: [
                  CircleAvatar(radius: 14, child: Icon(Icons.person, size: 16)),
                  SizedBox(width: 8),
                  Text('I am Chef Bot!'),
                ],
              ),
              SizedBox(height: 16),
              Row(
                mainAxisAlignment: MainAxisAlignment.end,
                children: [
                  Text('Hi Chef Bot!'),
                  SizedBox(width: 8),
                  CircleAvatar(radius: 14, child: Icon(Icons.person, size: 16)),
                ],
              ),
              SizedBox(height: 16),
              Divider(),
              TextField(
                decoration: InputDecoration(
                  hintText: 'Type a message...',
                  border: OutlineInputBorder(),
                ),
              ),
            ],
          ),
        ),
      ),

      floatingActionButton: Builder(
        builder: (context) => FloatingActionButton(
          onPressed: () => Scaffold.of(context).openEndDrawer(),
          child: const Icon(Icons.chat_outlined),
        ),
      ),
    );
  }
}
