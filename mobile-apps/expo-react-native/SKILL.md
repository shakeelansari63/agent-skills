---
name: Expo React Native
description: Build cross-platform mobile apps with Expo, React Native, TypeScript, Expo Router, React Native Paper, and a layered feature-based architecture. Use when creating, modifying, or reviewing screens, navigation, components, hooks, services, models, persistence, theming, dialogs, or Expo/EAS configuration.
---

# Expo React Native

A practical guide for building cross-platform (iOS, Android, Web) mobile apps with
Expo and a clean, layered TypeScript architecture.

## Stack assumptions

- **Expo** (current SDK) with the **New Architecture** enabled
- **React Native** + **TypeScript (strict)**
- **Expo Router** for file-based routing; **React Navigation** (Drawer, etc.) under the hood
- **React Native Paper** (Material Design 3) for UI and theming
- **@gorhom/bottom-sheet** for modal dialogs/sheets
- **@react-native-async-storage/async-storage** for local persistence
- **react-native-gesture-handler**, **react-native-reanimated**, **react-native-safe-area-context**
- **EAS** for building and submitting

If the project already has its own libraries, follow the project's choices. Use the
patterns here as the default architecture when starting fresh or extending.

## When to use this skill

Use it when:

- Adding a new screen, route, feature, dialog, or reusable component
- Implementing navigation (drawer, tabs, stacks) with Expo Router
- Adding local persistence, API calls, or domain logic
- Implementing dark/light theming, alerts, or shared UI primitives
- Setting up TypeScript, ESLint, app config, or EAS build profiles
- Reviewing architecture for separation of concerns and cross-platform behavior

## Architecture at a glance

The app is organized in layers with one-directional dependencies:

```
app/                Route entry points (thin wrappers; no business logic)
  │
components/         Presentation
  ├── <feature>/    Feature-specific pages, cards, dialogs
  └── shared/       Generic reusable UI primitives
  │
hooks/              Use-case / facade layer (React state + orchestration)
  │
services/           Framework-agnostic logic and I/O (no React)
  │
models/             TypeScript type definitions only
constants/          Static configuration and design tokens
context/            React context objects + provider contracts
```

**Dependency rules**

- `app/` may import components and navigation hooks only.
- `components/` may import `hooks/`, `models/`, `constants/`, `context/`, and `components/shared`.
- `hooks/` may import `services/`, `models/`, `constants/`, `context/`, and other `hooks/`.
- `services/` must not import React, hooks, components, or context. Keep them pure/testable.
- `models/` contains types only — no runtime code.
- `constants/` contains static values — no side effects.
- Feature folders must not import each other; promote genuinely reusable code to
  `components/shared/`, `hooks/`, or `services/`.

## Recommended project structure

```
project/
├── app/                          # Expo Router routes (file-based)
│   ├── _layout.tsx               # Root layout: providers, theme, drawer, alerts
│   ├── index.tsx                 # "/" route
│   ├── notes.tsx                 # "/notes" route
│   └── settings.tsx              # "/settings" route
├── components/
│   ├── home/                     # Feature components (screen/page + cards + dialogs)
│   │   └── HomePage.tsx
│   ├── notes/
│   │   ├── NotesPage.tsx
│   │   ├── NoteCard.tsx
│   │   └── CreateUpdateNoteDialog.tsx
│   ├── settings/
│   │   └── SettingsPage.tsx
│   └── shared/                   # Generic reusable UI
│       ├── TopAppBar.tsx
│       ├── TitleWithIcon.tsx
│       ├── SafeScrollView.tsx
│       ├── BottomFab.tsx
│       ├── Dialog.tsx
│       ├── DialogTextInput.tsx
│       ├── Dropdown.tsx
│       └── AlertViewer.tsx
├── hooks/                        # Use-case facades and shared hooks
│   ├── useDataProvider.ts
│   ├── useNotes.ts
│   ├── useAlert.ts
│   ├── useAppTheme.ts
│   └── useDrawer.ts
├── services/                     # Business logic and I/O (framework-agnostic)
│   ├── DataService.ts            # Generic key-value / list persistence
│   ├── ApiService.ts             # HTTP client helpers
│   └── ThemeService.ts           # Paper + Navigation theme assembly
├── models/                       # Pure TypeScript types
│   ├── Note.ts
│   └── AlertContext.ts
├── context/                      # React context objects
│   └── Alert.ts
├── constants/                    # Static config and tokens
│   ├── Colors.ts
│   ├── Links.ts
│   └── StorageKeys.ts
├── assets/
│   └── images/
├── .github/workflows/            # CI (e.g. EAS build)
├── app.json                      # Expo app config
├── eas.json                      # EAS build/submit profiles
├── eslint.config.js              # eslint-config-expo flat config
├── metro.config.js
└── tsconfig.json                 # strict + "@/*" path alias
```

**Conventions**

- Folder name = feature name, lowercase (`notes/`, `settings/`).
- One main `*Page.tsx` per feature; route files in `app/` render it.
- Components: `PascalCase.tsx`; hooks: `useThing.ts`; services: `ThingService.ts`.
- Models: `PascalCase.ts`, singular entity names; prefer `type` over `interface` for data shapes.
- Always import via the `@/` alias (`@/hooks/useAlert`), never long relative chains.
- Use Expo's config plugins and typed routes; enable `experiments.typedRoutes`.

## Core patterns

### 1. Root layout: providers in a fixed order

Wrap the app once in `app/_layout.tsx`. Order matters: gesture handler and
bottom-sheet providers must wrap sheets; theme providers must wrap Paper and
Navigation; alert context wraps the navigation tree so any screen can use it.

```tsx
// app/_layout.tsx
import React from "react";
import { useColorScheme } from "react-native";
import { PaperProvider, Portal } from "react-native-paper";
import { ThemeProvider } from "@react-navigation/native";
import { GestureHandlerRootView } from "react-native-gesture-handler";
import { BottomSheetModalProvider } from "@gorhom/bottom-sheet";
import { useRouter } from "expo-router";

import { themes } from "@/services/ThemeService";
import { useAlert } from "@/hooks/useAlert";
import { AlertContext } from "@/context/Alert";
import AlertViewer from "@/components/shared/AlertViewer";
import AppDrawer, {
  type DrawerItemInfo,
  type DrawerItemsInSections,
} from "@/components/shared/AppDrawer";

function DrawerNavigator() {
  const router = useRouter();

  const rootItems: DrawerItemInfo[] = [
    { key: "index", label: "Home", icon: "home-outline", onPress: () => router.navigate("/") },
  ];

  const manageItems: DrawerItemInfo[] = [
    { key: "notes", label: "Notes", icon: "note-outline", onPress: () => router.navigate("/notes") },
    { key: "settings", label: "Settings", icon: "cog-outline", onPress: () => router.navigate("/settings") },
  ];

  const drawerItems: DrawerItemsInSections = {
    root: rootItems,
    sections: [{ title: "Manage", items: manageItems }],
  };

  return <AppDrawer drawerItems={drawerItems} />;
}

export default function RootLayout() {
  const alert = useAlert();
  const colorScheme = useColorScheme();
  const theme = colorScheme === "dark" ? themes.darkTheme : themes.lightTheme;

  return (
    <PaperProvider theme={theme}>
      <ThemeProvider value={theme}>
        <Portal.Host>
          <GestureHandlerRootView style={{ flex: 1 }}>
            <BottomSheetModalProvider>
              <AlertViewer
                visible={alert.visible}
                message={alert.message}
                alertType={alert.alertType}
                onDismiss={alert.hideAlert}
              />
              <AlertContext.Provider value={alert}>
                <DrawerNavigator />
              </AlertContext.Provider>
            </BottomSheetModalProvider>
          </GestureHandlerRootView>
        </Portal.Host>
      </ThemeProvider>
    </PaperProvider>
  );
}
```

### 2. Route files are thin wrappers

Each `app/*.tsx` route composes the top app bar, the drawer toggle, and a feature
`*Page` component. Keep route files free of data loading and business logic.

```tsx
// app/notes.tsx
import TopAppBar from "@/components/shared/TopAppBar";
import TitleWithIcon from "@/components/shared/TitleWithIcon";
import NotesPage from "@/components/notes/NotesPage";
import { useDrawer } from "@/hooks/useDrawer";

export default function NotesRoute() {
  const { toggleDrawer } = useDrawer();

  return (
    <>
      <TopAppBar
        leftComponent={<TitleWithIcon title="Notes" showIcon />}
        onTitlePressed={toggleDrawer}
      />
      <NotesPage />
    </>
  );
}
```

### 3. Models: plain type definitions

```ts
// models/Note.ts
export type Note = {
  id: string;
  title: string;
  body: string;
  createdAt: number;
  updatedAt: number;
};
```

Keep domain types in `models/`. Context contracts can live there too:

```ts
// models/AlertContext.ts
export type AlertContextModel = {
  visible: boolean;
  message: string;
  alertType: "info" | "warn" | "error";
  showInfoAlert: (message: string) => void;
  showErrorAlert: (message: string) => void;
  hideAlert: () => void;
};
```

### 4. Constants: static config and tokens

```ts
// constants/StorageKeys.ts
export const StorageKeys = {
  notes: "NOTES",
  preferences: "PREFERENCES",
} as const;

// constants/Links.ts
export const EXTERNAL_LINKS = {
  website: "https://example.com",
  support: "https://example.com/support",
};

// constants/Colors.ts — provide light/dark Material 3 color schemes.
// Each palette must cover the full MD3 color schema (primary, onPrimary,
// surface, elevation levels, etc.) so Paper and Navigation themes merge cleanly.
export const ThemeColor = {
  lightColors: { colors: { /* ...MD3 color tokens... */ } },
  darkColors: { colors: { /* ...MD3 color tokens... */ } },
};
```

### 5. Services: generic persistence layer

Keep the storage service generic and free of feature knowledge. The hook layer
binds domain keys and entities to these helpers.

```ts
// services/DataService.ts
import AsyncStorage from "@react-native-async-storage/async-storage";

export type HasId = { id: string };

export const saveRowToStore = async (key: string, value: unknown) => {
  await AsyncStorage.setItem(key, JSON.stringify(value));
};

export const getRowFromStore = async <T>(key: string): Promise<T | null> => {
  const raw = await AsyncStorage.getItem(key);
  return raw ? (JSON.parse(raw) as T) : null;
};

export const getAllRowsFromListStore = async <T extends HasId>(
  key: string,
): Promise<T[]> => {
  const raw = await AsyncStorage.getItem(key);
  return raw ? (JSON.parse(raw) as T[]) : [];
};

export const getRowByIdFromListStore = async <T extends HasId>(
  key: string,
  id: string,
): Promise<T | null> => {
  const list = await getAllRowsFromListStore<T>(key);
  return list.find((item) => item.id === id) ?? null;
};

/** Insert new items at the front; update existing items in place. */
export const saveRowToListStore = async <T extends HasId>(key: string, value: T) => {
  const list = await getAllRowsFromListStore<T>(key);
  const next = [value, ...list.filter((item) => item.id !== value.id)];
  await AsyncStorage.setItem(key, JSON.stringify(next));
};

export const deleteRowFromListStore = async <T extends HasId>(
  key: string,
  id: string,
) => {
  const list = await getAllRowsFromListStore<T>(key);
  await AsyncStorage.setItem(
    key,
    JSON.stringify(list.filter((item) => item.id !== id)),
  );
};
```

### 6. Data provider hook: domain-bound CRUD facade

```ts
// hooks/useDataProvider.ts
import { Note } from "@/models/Note";
import { StorageKeys } from "@/constants/StorageKeys";
import {
  saveRowToListStore,
  getAllRowsFromListStore,
  getRowByIdFromListStore,
  deleteRowFromListStore,
} from "@/services/DataService";

export const useDataProvider = () => {
  const saveNote = async (note: Note) =>
    saveRowToListStore(StorageKeys.notes, note);

  const getAllNotes = async () =>
    getAllRowsFromListStore<Note>(StorageKeys.notes);

  const getNoteById = async (id: string) =>
    getRowByIdFromListStore<Note>(StorageKeys.notes, id);

  const deleteNote = async (id: string) =>
    deleteRowFromListStore<Note>(StorageKeys.notes, id);

  return { saveNote, getAllNotes, getNoteById, deleteNote };
};
```

For future replacement of AsyncStorage with SQLite/remote APIs, screens should
stay unchanged: only this hook (and the service behind it) changes.

### 7. Services: HTTP / external I/O

Use a small, strict fetch wrapper. Always check `response.ok`, read errors safely,
and guard JSON parsing with readable error messages.

```ts
// services/ApiService.ts
export type ApiError = {
  status: number;
  message: string;
};

export class HttpError extends Error {
  status: number;
  constructor(status: number, message: string) {
    super(`API error ${status}: ${message}`);
    this.status = status;
  }
}

export const requestJson = async <T>(
  url: string,
  init: RequestInit = {},
): Promise<T> => {
  const response = await fetch(url, {
    ...init,
    headers: {
      "Content-Type": "application/json",
      ...(init.headers ?? {}),
    },
  });

  const text = await response.text();
  if (!response.ok) {
    throw new HttpError(response.status, text.slice(0, 500) || response.statusText);
  }

  try {
    return JSON.parse(text) as T;
  } catch {
    throw new Error(`Invalid JSON response: ${text.slice(0, 500)}`);
  }
};
```

Rules:

- Centralize base URLs, headers, and auth in the service; never in components.
- Include optional tool/feature parameters explicitly, not via ad-hoc globals.
- Do not log secrets, API keys, or full auth headers.
- Return typed results; throw typed errors for the UI layer to surface.

### 8. Feature hook: orchestrate state and services

Feature hooks compose data providers and services, exposing a small API to
components. They are the place for loading/error state and async workflows.

```ts
// hooks/useNotes.ts
import { useCallback, useEffect, useState } from "react";
import { Note } from "@/models/Note";
import { useDataProvider } from "./useDataProvider";

export const useNotes = () => {
  const data = useDataProvider();
  const [notes, setNotes] = useState<Note[]>([]);
  const [loading, setLoading] = useState(true);

  const refresh = useCallback(async () => {
    setLoading(true);
    try {
      setNotes(await data.getAllNotes());
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    void refresh();
  }, [refresh]);

  const remove = async (id: string) => {
    await data.deleteNote(id);
    await refresh();
  };

  return { notes, loading, refresh, remove };
};
```

### 9. Context + hook pattern (app-wide notifications)

Split context creation from state logic, and use a hook to provide the value.

```ts
// context/Alert.ts
import { createContext } from "react";
import { AlertContextModel } from "@/models/AlertContext";

export const AlertContext = createContext<AlertContextModel>({
  visible: false,
  message: "",
  alertType: "info",
  showInfoAlert: () => {},
  showErrorAlert: () => {},
  hideAlert: () => {},
});
```

```ts
// hooks/useAlert.ts
import { useState } from "react";
import { AlertContextModel } from "@/models/AlertContext";

export const useAlert = (): AlertContextModel => {
  const [visible, setVisible] = useState(false);
  const [message, setMessage] = useState("");
  const [alertType, setAlertType] = useState<"info" | "warn" | "error">("info");

  const show = (type: "info" | "warn" | "error", text: string) => {
    setAlertType(type);
    setMessage(text);
    setVisible(true);
    setTimeout(() => setVisible(false), 2500);
  };

  return {
    visible,
    message,
    alertType,
    showInfoAlert: (text) => show("info", text),
    showErrorAlert: (text) => show("error", text),
    hideAlert: () => setVisible(false),
  };
};
```

Consume via `useContext(AlertContext)` inside features that may not be under the
provider (e.g. dialogs), or expose an `useAlertContext()` helper. Render the
viewer once at the root so no screen needs to mount it:

```tsx
// components/shared/AlertViewer.tsx
import { Portal, Snackbar, Text } from "react-native-paper";
import { useAppTheme } from "@/hooks/useAppTheme";

type Props = {
  visible: boolean;
  message: string;
  alertType: "info" | "warn" | "error";
  onDismiss: () => void;
};

const AlertViewer = ({ visible, message, alertType, onDismiss }: Props) => {
  const theme = useAppTheme();
  const color =
    alertType === "error"
      ? theme.colors.error
      : alertType === "warn"
        ? theme.colors.tertiary
        : theme.colors.primary;

  return (
    <Portal>
      <Snackbar visible={visible} onDismiss={onDismiss}>
        <Text style={{ color }}>{message}</Text>
      </Snackbar>
    </Portal>
  );
};

export default AlertViewer;
```

### 10. Theming (Paper + React Navigation)

Assemble Material 3 themes and derived navigation themes in one service. Use
`deepmerge` (or equivalent) to merge Paper and Navigation theme shapes, and
derive the app theme type from the result.

```ts
// services/ThemeService.ts
import { MD3DarkTheme, MD3LightTheme, adaptNavigationTheme } from "react-native-paper";
import {
  DarkTheme as NavigationDarkTheme,
  DefaultTheme as NavigationDefaultTheme,
} from "@react-navigation/native";
import merge from "deepmerge";
import { ThemeColor } from "@/constants/Colors";

const MaterialDark = { ...MD3DarkTheme, colors: { ...MD3DarkTheme.colors, ...ThemeColor.darkColors.colors } };
const MaterialLight = { ...MD3LightTheme, colors: { ...MD3LightTheme.colors, ...ThemeColor.lightColors.colors } };

const { LightTheme, DarkTheme } = adaptNavigationTheme({
  reactNavigationLight: NavigationDefaultTheme,
  reactNavigationDark: NavigationDarkTheme,
  materialDark: MaterialDark,
  materialLight: MaterialLight,
});

const paperLight = merge(LightTheme, MaterialLight);
const paperDark = merge(DarkTheme, MaterialDark);

export const themes = { lightTheme: paperLight, darkTheme: paperDark };
export type AppTheme = typeof paperLight;
```

```ts
// hooks/useAppTheme.ts
import { useTheme } from "react-native-paper";
import { AppTheme } from "@/services/ThemeService";

export const useAppTheme = () => useTheme<AppTheme>();
```

- Choose light/dark from `useColorScheme()` in the root layout (`userInterfaceStyle: "automatic"` in app config).
- Style with theme tokens (`theme.colors.primary`, `theme.colors.surface`, `theme.colors.elevation.level1`) instead of hard-coded colors.
- Keep brand color palettes in `constants/Colors.ts`, not in components.

### 11. Safe areas wrapper

Centralize safe-area handling in a shared wrapper. Feature screens use it instead
of repeating insets everywhere.

```tsx
// components/shared/SafeScrollView.tsx
import { ScrollView, View } from "react-native";
import { useSafeAreaInsets } from "react-native-safe-area-context";

type Props = {
  unsafeTop?: boolean;
  unsafeBottom?: boolean;
  extraXPadding?: boolean;
  scrollable?: boolean;
  children: React.ReactNode;
};

const SafeScrollView = ({
  unsafeTop,
  unsafeBottom,
  extraXPadding,
  scrollable,
  children,
}: Props) => {
  const insets = useSafeAreaInsets();
  const Container = scrollable ? ScrollView : View;

  return (
    <Container
      style={{
        flex: 1,
        marginTop: unsafeTop ? 0 : insets.top,
        marginBottom: unsafeBottom ? 0 : insets.bottom,
        marginLeft: extraXPadding ? insets.left + 16 : insets.left,
        marginRight: extraXPadding ? insets.right + 16 : insets.right,
      }}
    >
      {children}
    </Container>
  );
};

export default SafeScrollView;
```

### 12. Bottom-sheet dialog pattern

Use one shared `Dialog` wrapper around `BottomSheetModal`, driven by a ref. All
feature dialogs receive `ref` plus an optional entity (`null` for create).

```tsx
// components/shared/Dialog.tsx
import { Platform, View, useWindowDimensions } from "react-native";
import {
  BottomSheetModal,
  BottomSheetScrollView,
  BottomSheetBackdrop,
  type BottomSheetBackdropProps,
} from "@gorhom/bottom-sheet";
import { Card, Surface } from "react-native-paper";
import { useAppTheme } from "@/hooks/useAppTheme";

type Props = {
  title: string;
  ref: React.RefObject<BottomSheetModal | null>;
  children: React.ReactNode | React.ReactNode[];
};

const Dialog = ({ ref, title, children }: Props) => {
  const theme = useAppTheme();
  const { height } = useWindowDimensions();

  const backdrop = (props: BottomSheetBackdropProps) => (
    <BottomSheetBackdrop {...props} appearsOnIndex={0} disappearsOnIndex={-1} />
  );

  return (
    <BottomSheetModal
      ref={ref}
      enableDynamicSizing
      maxDynamicContentSize={height * 0.8}
      backdropComponent={backdrop}
      backgroundStyle={{ backgroundColor: theme.colors.elevation.level1 }}
      handleIndicatorStyle={{ backgroundColor: theme.colors.onBackground }}
      keyboardBehavior={Platform.OS === "ios" ? "extend" : "interactive"}
      keyboardBlurBehavior="restore"
      android_keyboardInputMode="adjustPan"
      enableBlurKeyboardOnGesture
    >
      <BottomSheetScrollView>
        <Surface mode="flat" style={{ marginVertical: 8, marginHorizontal: 16 }}>
          <Card.Title title={title} titleVariant="titleLarge" />
          {children}
        </Surface>
        <View style={{ padding: 10 }} />
      </BottomSheetScrollView>
    </BottomSheetModal>
  );
};

export default Dialog;
```

**Important:** inside bottom sheets, render inputs with `BottomSheetTextInput`
(not plain `TextInput`) so keyboard focus and scrolling behave correctly.

```tsx
// components/shared/DialogTextInput.tsx
import { TextInput, type TextInputProps } from "react-native-paper";
import { BottomSheetTextInput } from "@gorhom/bottom-sheet";

const DialogTextInput = (props: TextInputProps) => (
  <TextInput
    {...props}
    style={{ marginBottom: 10 }}
    render={(inputProps) => <BottomSheetTextInput {...inputProps} />}
  />
);

export default DialogTextInput;
```

### 13. Feature page: list + FAB + create/update dialog

Pages own feature state, load from the data layer on mount, reload after
mutations, and render empty states. Use `FlatList` for lists and a shared FAB.

```tsx
// components/notes/NotesPage.tsx
import React, { useCallback, useRef, useState } from "react";
import { FlatList } from "react-native";
import { Card, IconButton, Button, Text } from "react-native-paper";
import type { BottomSheetModal } from "@gorhom/bottom-sheet";

import SafeScrollView from "@/components/shared/SafeScrollView";
import BottomFab from "@/components/shared/BottomFab";
import CreateUpdateNoteDialog from "@/components/notes/CreateUpdateNoteDialog";
import { useDataProvider } from "@/hooks/useDataProvider";
import { Note } from "@/models/Note";

const NotesPage = () => {
  const data = useDataProvider();
  const dialogRef = useRef<BottomSheetModal>(null);
  const [notes, setNotes] = useState<Note[]>([]);
  const [selected, setSelected] = useState<Note | null>(null);

  const reload = useCallback(async () => {
    setNotes(await data.getAllNotes());
  }, []);

  React.useEffect(() => {
    void reload();
  }, [reload]);

  const openCreate = () => {
    setSelected(null);
    dialogRef.current?.present();
  };

  const openEdit = (note: Note) => {
    setSelected(note);
    dialogRef.current?.present();
  };

  const remove = async (id: string) => {
    await data.deleteNote(id);
    await reload();
  };

  return (
    <>
      <SafeScrollView extraXPadding unsafeTop>
        {notes.length === 0 ? (
          <Text variant="bodyLarge" style={{ textAlign: "center", marginTop: 32 }}>
            No notes yet.
          </Text>
        ) : (
          <FlatList
            data={notes}
            keyExtractor={(item) => item.id}
            renderItem={({ item }) => (
              <Card style={{ marginBottom: 12 }}>
                <Card.Title
                  title={item.title || "Untitled"}
                  right={(props) => (
                    <>
                      <IconButton {...props} icon="pencil" onPress={() => openEdit(item)} />
                      <IconButton {...props} icon="delete" onPress={() => remove(item.id)} />
                    </>
                  )}
                />
              </Card>
            )}
          />
        )}
      </SafeScrollView>

      <CreateUpdateNoteDialog note={selected} ref={dialogRef} onSaved={reload} />
      <BottomFab icon="plus" action={openCreate} />
    </>
  );
};

export default NotesPage;
```

```tsx
// components/shared/BottomFab.tsx
import { FAB } from "react-native-paper";
import { useSafeAreaInsets } from "react-native-safe-area-context";

type Props = { icon: string; action: () => void };

const BottomFab = ({ icon, action }: Props) => {
  const insets = useSafeAreaInsets();
  return (
    <FAB
      icon={icon}
      onPress={action}
      style={{ position: "absolute", margin: 16, bottom: insets.bottom, right: 0 }}
    />
  );
};

export default BottomFab;
```

### 14. Create/Update dialog: uncontrolled inputs + refs

For bottom sheets with dynamic sizing, **use uncontrolled inputs**: hold the
current text in refs, sync on `onBlur`, and read the refs on save. This avoids
layout flicker/input reset issues during sheet resizing. Generate IDs with
`expo-crypto` (`Crypto.randomUUID()`).

```tsx
// components/notes/CreateUpdateNoteDialog.tsx
import React from "react";
import { Button, Card } from "react-native-paper";
import * as Crypto from "expo-crypto";
import type { BottomSheetModal } from "@gorhom/bottom-sheet";

import Dialog from "@/components/shared/Dialog";
import DialogTextInput from "@/components/shared/DialogTextInput";
import { useDataProvider } from "@/hooks/useDataProvider";
import { useAlertContext } from "@/hooks/useAlertContext";
import { Note } from "@/models/Note";

type Props = {
  note: Note | null;
  ref: React.RefObject<BottomSheetModal | null>;
  onSaved: () => void;
};

const CreateUpdateNoteDialog = ({ note, ref, onSaved }: Props) => {
  const data = useDataProvider();
  const alert = useAlertContext();

  const [target, setTarget] = React.useState<Note>(() => makeEmptyNote());
  const titleRef = React.useRef("");
  const bodyRef = React.useRef("");

  function makeEmptyNote(): Note {
    const now = Date.now();
    return { id: Crypto.randomUUID(), title: "", body: "", createdAt: now, updatedAt: now };
  }

  React.useEffect(() => {
    const current = note ?? makeEmptyNote();
    setTarget(current);
    titleRef.current = current.title;
    bodyRef.current = current.body;
  }, [note]);

  const close = () => {
    ref.current?.dismiss();
    setTarget(makeEmptyNote());
    titleRef.current = "";
    bodyRef.current = "";
  };

  const save = async () => {
    const title = titleRef.current || target.title;
    const body = bodyRef.current || target.body;

    if (!title.trim()) {
      alert.showErrorAlert("Title is required");
      return;
    }

    await data.saveNote({
      ...target,
      title: title.trim(),
      body,
      updatedAt: Date.now(),
    });
    onSaved();
    close();
  };

  return (
    <Dialog ref={ref} title={note ? `Update ${note.title}` : "Create Note"}>
      <Card.Content>
        <DialogTextInput
          label="Title"
          mode="outlined"
          defaultValue={target.title}
          onChangeText={(t) => (titleRef.current = t)}
          onBlur={() => setTarget((prev) => ({ ...prev, title: titleRef.current }))}
        />
        <DialogTextInput
          label="Body"
          mode="outlined"
          multiline
          numberOfLines={4}
          defaultValue={target.body}
          onChangeText={(t) => (bodyRef.current = t)}
          onBlur={() => setTarget((prev) => ({ ...prev, body: bodyRef.current }))}
        />
      </Card.Content>
      <Card.Actions>
        <Button onPress={close}>Cancel</Button>
        <Button onPress={save}>Save</Button>
      </Card.Actions>
    </Dialog>
  );
};

export default CreateUpdateNoteDialog;
```

Guidelines:

- Parent owns dialog visibility via `ref`; pass `onSaved` and reload data after save.
- Guard on `entity?.id` (not `entity`) when deciding create vs update.
- Reset form state on cancel and when the entity changes.
- Validate before persisting; surface failures through the alert context.
- Use a stable ID generation source (`expo-crypto`), never `Math.random()`.

### 15. Shared navigation and UI primitives

Keep these small and generic:

```tsx
// hooks/useDrawer.ts
import { DrawerActions } from "@react-navigation/native";
import { useNavigation } from "expo-router";

export const useDrawer = () => {
  const navigation = useNavigation();
  const toggleDrawer = () => navigation.dispatch(DrawerActions.toggleDrawer());
  return { toggleDrawer };
};
```

```tsx
// components/shared/TopAppBar.tsx (shape)
import { Appbar } from "react-native-paper";

type Props = {
  backAction?: () => void;
  leftComponent?: React.ReactNode;
  title?: string;
  rightAction?: () => void;
  rightIcon?: string;
  onTitlePressed?: () => void;
};

const TopAppBar = ({ backAction, leftComponent, title, rightAction, rightIcon, onTitlePressed }: Props) => (
  <Appbar.Header mode="small">
    {backAction && <Appbar.BackAction onPress={backAction} />}
    <Appbar.Content title={leftComponent ?? title ?? " "} onPress={onTitlePressed} />
    {(rightAction || rightIcon) && (
      <Appbar.Action icon={rightIcon ?? "dots-vertical"} onPress={rightAction} />
    )}
  </Appbar.Header>
);

export default TopAppBar;
```

`Dropdown` pattern: a controlled `Menu` anchored to a `TouchableRipple` wrapping a
non-editable Paper `TextInput` (`right` icon `menu-up`/`menu-down`), sized from
the anchor's `onLayout` width, with `Menu.Item` rows (icon + label) and optional
`Divider`s. Expose `options: { name; value; icon? }[]`, `value`, `onSelect`,
`label`, `mode`, and `disabled`.

Other useful shared primitives: `TitleWithIcon` (title + trailing icon, pressable
to toggle drawer), `Row` (flex row with justify/align props), `AppAvatar`,
`HapticTab` (wraps haptic feedback on tab press), and a custom drawer component
that renders sections of items with Paper icons.

### 16. Keyboard handling

- Chat/input screens: wrap content + input in a `KeyboardAvoidingView` with
  `flex: 1` layout so the input remains visible when the keyboard opens.
  Use `behavior={Platform.OS === "ios" ? "padding" : "height"}` (or project
  equivalent) and `keyboardVerticalOffset` when a header is present.
- Bottom sheets: configure `keyboardBehavior` per platform (`"extend"` on iOS,
  `"interactive"` on Android), `keyboardBlurBehavior="restore"`,
  `android_keyboardInputMode="adjustPan"`, and use `BottomSheetTextInput`.
- Always dismiss the keyboard on submit (`Keyboard.dismiss()`) and on scroll
  where appropriate (`keyboardShouldPersistTaps="handled"` on scroll views with
  tappable children).

### 17. Cross-platform behavior

- Test flows on iOS, Android, and Web when feasible; run `expo start --web`
  early because web often surfaces missing polyfills or unsupported APIs.
- Prefer cross-platform primitives from Paper/Expo over raw platform APIs; when
  branching, isolate it in a small helper or shared component using `Platform.OS`
  or `Platform.select`.
- Use `useWindowDimensions()` for responsive sizing (dialogs, grids, breakpoints).
- Respect safe areas with `react-native-safe-area-context`; avoid hard-coded
  status-bar/notch paddings.
- Respect reduced motion/accessibility where animations exist; gate haptics on
  platform capability (web/iOS differences).
- Config plugins: add native modules via `app.json` `plugins`, not manual native
  edits, so EAS builds work.
- `app.json` essentials: `scheme`, `orientation`, `userInterfaceStyle:
  "automatic"`, `newArchEnabled: true`, adaptive icon config, splash-screen
  plugin, `web.output` (static), and `experiments.typedRoutes`.

### 18. Tooling and build configuration

- **TypeScript**: `strict: true`, path alias `@/*` → root, includes `.expo/types`
  and `expo-env.d.ts` for typed routes.
- **ESLint**: flat config using `eslint-config-expo`; ignore build output (`dist/`).
- **Metro**: default config via `expo/metro-config` (add customizations only when needed).
- **Scripts**: `start`, `android`, `ios`, `web`, `lint`; keep platform-specific
  hacks out of shared scripts.
- **EAS (`eas.json`)**: profiles for `development` (`developmentClient`, internal
  distribution), `preview` (internal, e.g. Android APK), and `production`
  (`autoIncrement: true`); configure `submit.production`.
- **CI**: run `npm ci`, type-check (`tsc --noEmit`), lint, and trigger EAS builds
  from a workflow. Never commit secrets; use Expo/EAS secrets or CI env vars.

## Coding guidelines

### TypeScript

- Keep `strict` on; no implicit `any`; prefer explicit types on public hook/service APIs.
- Use `type` for data shapes and unions; use interfaces for extendable props if preferred, consistently.
- Prefer discriminated unions (`kind: "a" | "b"`) over boolean flags for variants.
- Avoid `as` assertions; when validating external data, narrow with checks.
- Keep `models/` free of runtime code and imports from higher layers.

### React & components

- Function components + hooks only. Keep components focused; extract cards,
  list items, and dialogs into their own files under the feature folder.
- Derive state instead of duplicating it; use `useCallback`/`useMemo` where it
  meaningfully stabilizes dependencies.
- Every list item needs a stable `key` (use entity `id`), never array index for
  mutable lists.
- Clean up async work in effects (cancellation flag or ignore after unmount) to
  avoid state updates on unmounted components.
- Avoid expensive work in render; memoize derived data when needed.
- Never mutate state directly; use functional `setState(prev => ...)`.
- Use `React.useEffect` dependencies accurately; avoid disabling lint rules.

### Styling & UX

- Use React Native Paper components (`Card`, `Button`, `List`, `Chip`, `TextInput`,
  `FAB`, `Snackbar`, `Appbar`, `Portal`) and theme tokens.
- Avoid magic numbers/colors in feature components; put shared tokens in
  `constants/` and spacing/typography in shared components or theme.
- Provide empty states for lists and disabled/loading states for async actions.
- Disable submit buttons during in-flight saves to prevent double submission.
- Feedback for errors via alert/snackbar; confirm destructive deletes.
- Keep touch targets ≥44pt (Paper defaults); use safe areas and `FlatList` for
  long lists.

### Data, state & performance

- Screens never touch `AsyncStorage`/`fetch` directly; go through hooks/services.
- Keep storage keys centralized in `constants/` (or the data hook); never scatter strings.
- Wrap `JSON.parse` in error handling; handle corrupt/missing data gracefully.
- Prefer list-storage helpers with entity IDs for upsert/delete; preserve a
  deterministic ordering (e.g. newest first).
- Avoid re-fetching on every render; load in effects or explicit handlers and
  refresh after mutations.
- Keep network timeouts and error messages readable; truncate large response
  bodies in errors to avoid noisy UI.

### Navigation

- Define drawer/route items as typed arrays with `key`, `label`, `icon`, `onPress`.
- Route files only compose `TopAppBar` + feature `*Page`; no effects/state there.
- Use `expo-router` hooks (`useRouter`, `useNavigation`) and `router.navigate`.
- Keep screen titles/icons in the route wrapper, not deep in feature components.

### Code hygiene

- Remove dead code, unused exports/imports/files, and empty placeholders.
- Keep files cohesive and small; extract at ~200–300 lines if responsibilities mix.
- Name booleans and handlers clearly (`isLoading`, `handleSave`, `openEdit`).
- Comment only non-obvious decisions; avoid commented-out code.
- Keep indentation/formatting consistent and run `expo lint` + TypeScript checks.
- Do not commit `.expo/`, `node_modules/`, build artifacts, or secrets; keep
  `.gitignore` up to date.

## Adding a new feature — checklist

1. Define domain types in `models/`.
2. Add static keys/config in `constants/`.
3. Add/extend generic services in `services/` if new storage or I/O is needed.
4. Add domain methods to `hooks/useDataProvider.ts` (or a dedicated feature hook).
5. Create `components/<feature>/<Feature>Page.tsx` plus cards/dialogs.
6. Create `app/<feature>.tsx` as a thin route wrapper (`TopAppBar` + page).
7. Register the route in the drawer config in `app/_layout.tsx`.
8. Use shared primitives (`SafeScrollView`, `Dialog`, `DialogTextInput`, `Dropdown`,
   `BottomFab`, `AlertViewer`) instead of duplicating UI logic.
9. Validate inputs, handle errors/empty/loading states, and test on iOS/Android/Web.
10. Run lint + type-check; remove unused code; update docs if setup changed.

## Common pitfalls to avoid

- Putting data logic or direct storage calls inside components/routes.
- Using plain `TextInput` inside bottom sheets (breaks keyboard/scroll).
- Controlled inputs inside dynamically sized bottom sheets causing flicker — use
  refs + `onBlur` sync instead.
- Checking `if (entity)` when an empty object with `id: ""` may be truthy —
  check `entity?.id`.
- Rendering `AlertViewer` per screen instead of once at the root.
- Missing providers in the root layout (gesture handler, bottom sheet, portal,
  Paper theme, navigation theme, alert context).
- Hard-coded colors ignoring dark mode; missing safe areas; `flex: 1` missing
  on `GestureHandlerRootView` or keyboard-avoiding containers.
- Leaving `console.log` debug noise or unused code in shared hooks/components.
- Importing feature folders from each other instead of sharing through `shared/` or `hooks/`.
- Storing API keys directly in source; use environment/config and never log them.
