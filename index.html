
import SwiftUI

struct Character: Identifiable, Codable {
    var id = UUID()
    var name: String
    var emoji: String
    var job: String
    var age: Int
    var money: Int
    var happiness: Int
    var energy: Int
    var hunger: Int

    static let jobs = [
        "Sans emploi",
        "Médecin",
        "Policier",
        "Pompier",
        "Cuisinier",
        "Professeur",
        "Astronaute",
        "Artiste",
        "Ingénieur",
        "Jardinier",
        "Commerçant",
        "Musicien"
    ]

    var salary: Int {
        switch job {
        case "Médecin": return 180
        case "Policier": return 130
        case "Pompier": return 140
        case "Cuisinier": return 100
        case "Professeur": return 120
        case "Astronaute": return 250
        case "Artiste": return 90
        case "Ingénieur": return 170
        case "Jardinier": return 80
        case "Commerçant": return 110
        case "Musicien": return 100
        default: return 0
        }
    }
}

struct ContentView: View {
    @State private var characters: [Character] = []
    @State private var day = 1
    @State private var showingCreation = false
    @State private var selectedCharacter: Character?

    private let saveKey = "myLittleWorldCharacters"

    var body: some View {
        NavigationStack {
            ZStack {
                Color(red: 0.94, green: 0.95, blue: 0.91)
                    .ignoresSafeArea()

                VStack(spacing: 16) {
                    header

                    if characters.isEmpty {
                        emptyWorld
                    } else {
                        characterList
                    }

                    Spacer(minLength: 0)

                    Button(action: nextDay) {
                        Label("Passer au jour suivant", systemImage: "sun.max.fill")
                            .font(.headline)
                            .foregroundStyle(.white)
                            .frame(maxWidth: .infinity)
                            .padding()
                            .background(Color.green)
                            .clipShape(RoundedRectangle(cornerRadius: 16))
                    }
                    .padding(.horizontal)
                    .padding(.bottom, 10)
                }
            }
            .toolbar(.hidden, for: .navigationBar)
            .sheet(isPresented: $showingCreation) {
                CreateCharacterView { newCharacter in
                    characters.append(newCharacter)
                    saveCharacters()
                }
            }
            .sheet(item: $selectedCharacter) { character in
                CharacterDetailView(
                    character: character,
                    onUpdate: { updated in
                        updateCharacter(updated)
                    },
                    onDelete: {
                        characters.removeAll { $0.id == character.id }
                        saveCharacters()
                    }
                )
            }
            .onAppear {
                loadCharacters()
            }
        }
    }

    private var header: some View {
        HStack {
            VStack(alignment: .leading, spacing: 5) {
                Text("MY LITTLE WORLD")
                    .font(.system(size: 25, weight: .black))
                    .foregroundStyle(.green)

                Text("Jour \(day) • \(characters.count) habitants")
                    .font(.subheadline)
                    .foregroundStyle(.secondary)
            }

            Spacer()

            Button {
                showingCreation = true
            } label: {
                Image(systemName: "plus")
                    .font(.title2.bold())
                    .foregroundStyle(.white)
                    .frame(width: 50, height: 50)
                    .background(Color.green)
                    .clipShape(Circle())
            }
        }
        .padding()
    }

    private var emptyWorld: some View {
        VStack(spacing: 18) {
            Text("🏡")
                .font(.system(size: 75))

            Text("Ton monde est vide !")
                .font(.title2.bold())

            Text("Crée ton premier habitant et commence à construire sa vie.")
                .multilineTextAlignment(.center)
                .foregroundStyle(.secondary)

            Button("Créer mon premier personnage") {
                showingCreation = true
            }
            .font(.headline)
            .foregroundStyle(.white)
            .padding()
            .background(Color.green)
            .clipShape(RoundedRectangle(cornerRadius: 14))
        }
        .padding(30)
    }

    private var characterList: some View {
        ScrollView {
            LazyVStack(spacing: 12) {
                ForEach(characters) { character in
                    Button {
                        selectedCharacter = character
                    } label: {
                        CharacterCard(character: character)
                    }
                    .buttonStyle(.plain)
                }
            }
            .padding(.horizontal)
        }
    }

    private func nextDay() {
        day += 1

        for index in characters.indices {
            characters[index].money += characters[index].salary
            characters[index].energy = max(0, characters[index].energy - 10)
            characters[index].hunger = min(100, characters[index].hunger + 15)

            if characters[index].hunger > 70 {
                characters[index].happiness = max(
                    0,
                    characters[index].happiness - 10
                )
            } else {
                characters[index].happiness = min(
                    100,
                    characters[index].happiness + 3
                )
            }

            if characters[index].energy < 20 {
                characters[index].happiness = max(
                    0,
                    characters[index].happiness - 5
                )
            }
        }

        saveCharacters()
    }

    private func updateCharacter(_ updated: Character) {
        guard let index = characters.firstIndex(where: {
            $0.id == updated.id
        }) else { return }

        characters[index] = updated
        saveCharacters()
    }

    private func saveCharacters() {
        if let data = try? JSONEncoder().encode(characters) {
            UserDefaults.standard.set(data, forKey: saveKey)
        }
    }

    private func loadCharacters() {
        guard let data = UserDefaults.standard.data(forKey: saveKey),
              let saved = try? JSONDecoder().decode(
                [Character].self,
                from: data
              ) else { return }

        characters = saved
    }
}

struct CharacterCard: View {
    let character: Character

    var body: some View {
        HStack(spacing: 14) {
            Text(character.emoji)
                .font(.system(size: 42))
                .frame(width: 75, height: 75)
                .background(Color.white)
                .clipShape(RoundedRectangle(cornerRadius: 18))

            VStack(alignment: .leading, spacing: 6) {
                Text(character.name)
                    .font(.headline)
                    .foregroundStyle(.primary)

                Text(character.job)
                    .font(.subheadline)
                    .foregroundStyle(.secondary)

                Text("💰 \(character.money) pièces")
                    .font(.caption.bold())
                    .foregroundStyle(.green)
            }

            Spacer()

            Image(systemName: "chevron.right")
                .foregroundStyle(.secondary)
        }
        .padding()
        .background(.white)
        .clipShape(RoundedRectangle(cornerRadius: 20))
    }
}

struct CreateCharacterView: View {
    @Environment(\.dismiss) private var dismiss

    @State private var name = ""
    @State private var age = 20
    @State private var job = "Sans emploi"
    @State private var emoji = "😀"

    let onCreate: (Character) -> Void

    private let emojis = [
        "😀", "😎", "🥰", "🤠", "🤓",
        "👩", "👨", "🧑", "👩‍🚀", "👨‍🍳",
        "🧑‍🎨", "🧑‍⚕️", "🧑‍🚒", "🧑‍🏫"
    ]

    var body: some View {
        NavigationStack {
            Form {
                Section("Identité") {
                    TextField("Prénom du personnage", text: $name)

                    Stepper("Âge : \(age) ans", value: $age, in: 1...100)
                }

                Section("Apparence") {
                    Text("Choisis ton personnage")

                    LazyVGrid(
                        columns: Array(
                            repeating: GridItem(.flexible()),
                            count: 4
                        )
                    ) {
                        ForEach(emojis, id: \.self) { item in
                            Button {
                                emoji = item
                            } label: {
                                Text(item)
                                    .font(.system(size: 35))
                                    .frame(maxWidth: .infinity)
                                    .padding(8)
                                    .background(
                                        emoji == item
                                        ? Color.green.opacity(0.2)
                                        : Color.clear
                                    )
                                    .clipShape(RoundedRectangle(cornerRadius: 12))
                            }
                            .buttonStyle(.plain)
                        }
                    }
                }

                Section("Métier") {
                    Picker("Profession", selection: $job) {
                        ForEach(Character.jobs, id: \.self) { item in
                            Text(item).tag(item)
                        }
                    }
                }

                Section {
                    Button("Créer le personnage") {
                        let character = Character(
                            name: name.trimmingCharacters(
                                in: .whitespacesAndNewlines
                            ),
                            emoji: emoji,
                            job: job,
                            age: age,
                            money: 100,
                            happiness: 80,
                            energy: 100,
                            hunger: 20
                        )

                        onCreate(character)
                        dismiss()
                    }
                    .disabled(name.trimmingCharacters(
                        in: .whitespacesAndNewlines
                    ).isEmpty)
                }
            }
            .navigationTitle("Nouvel habitant")
            .navigationBarTitleDisplayMode(.inline)
            .toolbar {
                ToolbarItem(placement: .topBarTrailing) {
                    Button("Fermer") {
                        dismiss()
                    }
                }
            }
        }
    }
}

struct CharacterDetailView: View {
    @Environment(\.dismiss) private var dismiss
    @State var character: Character

    let onUpdate: (Character) -> Void
    let onDelete: () -> Void

    var body: some View {
        NavigationStack {
            Form {
                Section {
                    HStack {
                        Spacer()
                        Text(character.emoji)
                            .font(.system(size: 90))
                        Spacer()
                    }

                    Text(character.name)
                        .font(.title.bold())
                        .frame(maxWidth: .infinity)
                }

                Section("Informations") {
                    LabeledContent("Âge", value: "\(character.age) ans")
                    LabeledContent("Métier", value: character.job)
                    LabeledContent("Salaire quotidien", value: "\(character.salary) pièces")
                    LabeledContent("Argent", value: "\(character.money) pièces")
                }

                Section("État de vie") {
                    statRow("Bonheur", value: character.happiness, emoji: "❤️")
                    statRow("Énergie", value: character.energy, emoji: "⚡")
                    statRow("Faim", value: character.hunger, emoji: "🍎")
                }

                Section("Actions") {
                    Button("Manger (20 pièces)") {
                        guard character.money >= 20 else { return }

                        character.money -= 20
                        character.hunger = max(0, character.hunger - 35)
                        character.happiness = min(100, character.happiness + 5)
                        onUpdate(character)
                    }

                    Button("Se reposer") {
                        character.energy = min(100, character.energy + 30)
                        onUpdate(character)
                    }

                    Button("S'amuser") {
                        character.money = max(0, character.money - 10)
                        character.happiness = min(100, character.happiness + 20)
                        character.energy = max(0, character.energy - 10)
                        onUpdate(character)
                    }
                }

                Section {
                    Button("Supprimer ce personnage", role: .destructive) {
                        onDelete()
                        dismiss()
                    }
                }
            }
            .navigationTitle("Vie du personnage")
            .navigationBarTitleDisplayMode(.inline)
        }
    }

    private func statRow(
        _ title: String,
        value: Int,
        emoji: String
    ) -> some View {
        VStack(alignment: .leading, spacing: 6) {
            HStack {
                Text("\(emoji) \(title)")
                Spacer()
                Text("\(value)%")
                    .bold()
            }

            ProgressView(value: Double(value), total: 100)
                .tint(value < 25 ? .red : .green)
        }
    }
}
