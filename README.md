# ListadetareasRN

import { useState } from "react";
import {
  Alert,
  FlatList,
  SafeAreaView,
  StyleSheet,
  Text,
  TextInput,
  TouchableOpacity,
  View,
} from "react-native";

interface Task {
  id: string;
  title: string;
}

export default function HomeScreen() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [taskText, setTaskText] = useState("");
  const [showInput, setShowInput] = useState(false);

  const handleAddTask = () => {
    if (!taskText.trim()) {
      Alert.alert("Validación", "Debe ingresar una tarea.");
      return;
    }

    const newTask: Task = {
      id: Date.now().toString(),
      title: taskText.trim(),
    };

    setTasks((prev) => [...prev, newTask]);
    setTaskText("");
    setShowInput(false);
  };

  const handleDeleteTask = (id: string) => {
    Alert.alert(
      "Eliminar tarea",
      "¿Está seguro que desea eliminar la tarea?",
      [
        {
          text: "Cancelar",
          style: "cancel",
        },
        {
          text: "Eliminar",
          style: "destructive",
          onPress: () => {
            setTasks((prev) => prev.filter((task) => task.id !== id));
          },
        },
      ]
    );
  };

  const renderItem = ({ item }: { item: Task }) => (
    <View style={styles.taskCard}>
      <Text style={styles.taskText}>{item.title}</Text>

      <TouchableOpacity
        style={styles.deleteButton}
        onPress={() => handleDeleteTask(item.id)}
      >
        <Text style={styles.buttonText}>Eliminar</Text>
      </TouchableOpacity>
    </View>
  );

  return (
    <SafeAreaView style={styles.container}>
      <Text style={styles.title}>Task Manager</Text>

      {!showInput && (
        <TouchableOpacity
          style={styles.primaryButton}
          onPress={() => setShowInput(true)}
        >
          <Text style={styles.buttonText}>+ Nueva Tarea</Text>
        </TouchableOpacity>
      )}

      {showInput && (
        <View style={styles.formContainer}>
          <TextInput
            placeholder="Ingrese una tarea"
            value={taskText}
            onChangeText={setTaskText}
            style={styles.input}
          />

          <TouchableOpacity
            style={styles.saveButton}
            onPress={handleAddTask}
          >
            <Text style={styles.buttonText}>Guardar</Text>
          </TouchableOpacity>
        </View>
      )}

      <FlatList
        data={tasks}
        renderItem={renderItem}
        keyExtractor={(item) => item.id}
        ListEmptyComponent={
          <Text style={styles.emptyText}>
            No hay tareas registradas.
          </Text>
        }
      />
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    padding: 20,
    backgroundColor: "#F8FAFC",
  },

  title: {
    fontSize: 28,
    fontWeight: "700",
    textAlign: "center",
    marginBottom: 20,
    color: "#0F172A",
  },

  primaryButton: {
    backgroundColor: "#2563EB",
    padding: 15,
    borderRadius: 12,
    marginBottom: 20,
  },

  saveButton: {
    backgroundColor: "#16A34A",
    padding: 15,
    borderRadius: 12,
    marginTop: 10,
  },

  buttonText: {
    textAlign: "center",
    color: "#FFF",
    fontWeight: "600",
  },

  formContainer: {
    marginBottom: 20,
  },

  input: {
    backgroundColor: "#FFF",
    borderWidth: 1,
    borderColor: "#CBD5E1",
    borderRadius: 12,
    padding: 14,
  },

  taskCard: {
    backgroundColor: "#FFF",
    padding: 16,
    borderRadius: 12,
    marginBottom: 12,
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    elevation: 2,
  },

  taskText: {
    flex: 1,
    fontSize: 16,
    color: "#1E293B",
  },

  deleteButton: {
    backgroundColor: "#DC2626",
    paddingHorizontal: 15,
    paddingVertical: 10,
    borderRadius: 10,
  },

  emptyText: {
    textAlign: "center",
    marginTop: 40,
    color: "#64748B",
    fontSize: 16,
  },
});
